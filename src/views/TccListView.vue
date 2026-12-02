<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'
import api from '../services/api'

const tccs = ref([])
const alunosMap = ref({})
const professoresMap = ref({})
const carregando = ref(true)
const erro = ref('')

// Filtros
const busca = ref('')
const filtroStatus = ref('')
const filtroTipo = ref('')
const arquivosSelecionados = ref({})
const uploadEmAndamento = ref({})
const feedbackUpload = ref({})

// Toast e Modal de PDF
const toastMensagem = ref('')
const pdfPreview = ref(null)
const carregandoPdf = ref(false)
let toastTimer = null

function mostrarToast(texto) {
  toastMensagem.value = texto
  clearTimeout(toastTimer)
  toastTimer = setTimeout(() => {
    toastMensagem.value = ''
  }, 3500)
}

async function abrirPreviewPdf(tcc) {
  carregandoPdf.value = true
  pdfPreview.value = {
    titulo: tcc.titulo,
    urlOriginal: tcc.arquivo,
    blobUrl: '',
    erro: false,
  }

  try {
    const resposta = await axios.get(tcc.arquivo, { responseType: 'blob' })
    const pdfBlob = new Blob([resposta.data], { type: 'application/pdf' })
    pdfPreview.value.blobUrl = URL.createObjectURL(pdfBlob)
  } catch {
    pdfPreview.value.erro = true
  } finally {
    carregandoPdf.value = false
  }
}

function fecharPreviewPdf() {
  if (pdfPreview.value?.blobUrl) {
    URL.revokeObjectURL(pdfPreview.value.blobUrl)
  }
  pdfPreview.value = null
}

const statusOpcoes = [
  { value: '0', label: 'Em Elaboração', badge: 'bg-secondary' },
  { value: '1', label: 'Enviado', badge: 'bg-info text-dark' },
  { value: '2', label: 'Aprovado', badge: 'bg-success' },
  { value: '3', label: 'Reprovado', badge: 'bg-danger' },
]

function getBadgeClass(statusCode) {
  const found = statusOpcoes.find((s) => s.value === String(statusCode))
  return found ? found.badge : 'bg-secondary'
}

async function carregarDados() {
  carregando.value = true
  erro.value = ''
  try {
    const [resTccs, resAlunos, resProfs] = await Promise.all([
      api.getTccs(busca.value),
      api.getAlunos(),
      api.getProfessores(),
    ])

    tccs.value = resTccs.data
    alunosMap.value = Object.fromEntries(resAlunos.data.map((a) => [a.id, a]))
    professoresMap.value = Object.fromEntries(resProfs.data.map((p) => [p.id, p]))
  } catch (e) {
    erro.value = 'Não foi possível conectar à API. Verifique se o back-end Django está rodando na porta 8000.'
  } finally {
    carregando.value = false
  }
}

const tccsFiltrados = computed(() => {
  return tccs.value.filter((tcc) => {
    const matchStatus = !filtroStatus.value || String(tcc.status) === filtroStatus.value
    const matchTipo = !filtroTipo.value || tcc.tipo === filtroTipo.value
    return matchStatus && matchTipo
  })
})

async function alterarStatus(tcc, novoStatus) {
  try {
    const res = await api.updateTcc(tcc.id, { status: novoStatus })
    tcc.status = res.data.status
    tcc.status_display = res.data.status_display
    mostrarToast(`Status alterado para "${res.data.status_display}".`)
  } catch (e) {
    alert('Erro ao atualizar o status do TCC.')
  }
}

function selecionarArquivo(tccId, event) {
  const arquivo = event.target.files?.[0]
  if (!arquivo) return

  const nomePdf = arquivo.name.toLowerCase().endsWith('.pdf')
  const tipoValido = !arquivo.type || arquivo.type === 'application/pdf'
  if (!nomePdf || !tipoValido) {
    arquivosSelecionados.value[tccId] = null
    feedbackUpload.value[tccId] = {
      tipo: 'danger',
      mensagem: 'Selecione um arquivo PDF válido.',
    }
    event.target.value = ''
    return
  }

  arquivosSelecionados.value[tccId] = arquivo
  feedbackUpload.value[tccId] = null
}

function obterMensagemErroUpload(error) {
  const dados = error.response?.data
  if (!dados) return 'Não foi possível enviar o PDF. Verifique a conexão com a API.'
  if (typeof dados === 'string') return dados

  return Object.entries(dados)
    .map(([campo, mensagens]) => `${campo}: ${Array.isArray(mensagens) ? mensagens.join(' ') : mensagens}`)
    .join(' ')
}

async function enviarArquivo(tcc) {
  const arquivo = arquivosSelecionados.value[tcc.id]
  if (!arquivo || uploadEmAndamento.value[tcc.id]) return

  const formData = new FormData()
  formData.append('arquivo', arquivo)
  uploadEmAndamento.value[tcc.id] = true
  feedbackUpload.value[tcc.id] = null

  try {
    const resposta = await api.updateTcc(tcc.id, formData)
    tcc.arquivo = resposta.data.arquivo
    arquivosSelecionados.value[tcc.id] = null
    feedbackUpload.value[tcc.id] = {
      tipo: 'success',
      mensagem: 'PDF enviado com sucesso.',
    }
  } catch (error) {
    feedbackUpload.value[tcc.id] = {
      tipo: 'danger',
      mensagem: obterMensagemErroUpload(error),
    }
  } finally {
    uploadEmAndamento.value[tcc.id] = false
  }
}

onMounted(carregarDados)
</script>

<template>
  <div>
    <div class="d-flex justify-content-between align-items-center mb-4">
      <div>
        <h2 class="mb-0"><i class="fa-solid fa-graduation-cap me-2 text-primary"></i>Trabalhos de Conclusão de Curso
        </h2>
        <small class="text-muted">Listagem, busca, acompanhamento de status e documentos</small>
      </div>
      <router-link to="/tccs/novo" class="btn btn-primary">
        <i class="fa-solid fa-plus me-1"></i> Novo TCC
      </router-link>
    </div>

    <!-- Barra de Busca e Filtros -->
    <div class="card shadow-sm mb-4">
      <div class="card-body">
        <form @submit.prevent="carregarDados" class="row g-2 align-items-end">
          <div class="col-md-5">
            <label class="form-label small fw-semibold">Buscar (Título ou Resumo)</label>
            <div class="input-group">
              <input v-model="busca" type="text" class="form-control" placeholder="Digite palavras-chave..." />
              <button class="btn btn-outline-primary" type="submit">
                <i class="fa-solid fa-magnifying-glass"></i>
              </button>
            </div>
          </div>

          <div class="col-md-3">
            <label class="form-label small fw-semibold">Status</label>
            <select v-model="filtroStatus" class="form-select">
              <option value="">Todos os status</option>
              <option v-for="st in statusOpcoes" :key="st.value" :value="st.value">
                {{ st.label }}
              </option>
            </select>
          </div>

          <div class="col-md-3">
            <label class="form-label small fw-semibold">Tipo</label>
            <select v-model="filtroTipo" class="form-select">
              <option value="">Todos os tipos</option>
              <option value="MONOGRAFIA">Monografia</option>
              <option value="RELATORIO_ESTAGIO">Relatório de Estágio</option>
              <option value="RELATORIO_TECNICO">Relatório Técnico</option>
              <option value="ARTIGO">Artigo</option>
            </select>
          </div>

          <div class="col-md-1 d-grid">
            <button type="button" class="btn btn-outline-secondary" title="Limpar filtros"
              @click="busca = ''; filtroStatus = ''; filtroTipo = ''; carregarDados()">
              <i class="fa-solid fa-rotate-left"></i>
            </button>
          </div>
        </form>
      </div>
    </div>

    <!-- Feedback de Erro / Carregamento -->
    <div v-if="erro" class="alert alert-danger">{{ erro }}</div>
    <div v-else-if="carregando" class="text-center py-5">
      <div class="spinner-border text-primary" role="status"></div>
      <p class="mt-2 text-muted">Carregando TCCs...</p>
    </div>

    <!-- Lista de Cards -->
    <div v-else-if="tccsFiltrados.length === 0" class="alert alert-info">
      Nenhum TCC encontrado com os filtros selecionados.
    </div>

    <!-- TransitionGroup anima os cards ao filtrar -->
    <TransitionGroup v-else name="card-list" tag="div" class="row g-3">
      <div v-for="tcc in tccsFiltrados" :key="tcc.id" class="col-12">
        <div class="card shadow-sm">
          <div class="card-body">
            <div class="d-flex justify-content-between align-items-start gap-3">
              <div>
                <span class="badge bg-light text-dark border me-2">{{ tcc.tipo_display }}</span>
                <span class="badge bg-light text-dark border me-2">{{ tcc.idioma_display }}</span>
                <span v-if="tcc.semestre_letivo_defesa" class="badge bg-light text-dark border">
                  Defesa: {{ tcc.semestre_letivo_defesa }}
                </span>
                <h5 class="card-title mt-2 mb-1">{{ tcc.titulo }}</h5>
                <p class="mb-1 text-muted small">
                  <strong>Discente:</strong> {{ alunosMap[tcc.aluno]?.nome || `ID #${tcc.aluno}` }} |
                  <strong>Orientador(a):</strong> {{ professoresMap[tcc.orientador]?.nome || `ID #${tcc.orientador}` }}
                </p>
                <p class="card-text small text-secondary mb-2">{{ tcc.resumo }}</p>
              </div>

              <!-- Alteração rápida de status -->
              <div class="text-end" style="min-width: 190px;">
                <span class="badge mb-2 d-inline-block" :class="getBadgeClass(tcc.status)">
                  {{ tcc.status_display }}
                </span>
                <select :value="tcc.status" @change="alterarStatus(tcc, $event.target.value)"
                  class="form-select form-select-sm" aria-label="Alterar status do TCC">
                  <option v-for="st in statusOpcoes" :key="st.value" :value="st.value">
                    {{ st.label }}
                  </option>
                </select>
              </div>
            </div>

            <div class="d-flex justify-content-between align-items-center border-top pt-2 mt-2">
              <small class="text-muted">
                <i class="fa-solid fa-tags me-1"></i>{{ tcc.palavras_chave }}
              </small>
              <div class="d-flex gap-2">
                <!-- Botão para abrir PDF dentro do modal -->
                <button v-if="tcc.arquivo" type="button" class="btn btn-sm btn-outline-primary"
                  @click="abrirPreviewPdf(tcc)">
                  <i class="fa-solid fa-eye me-1"></i> Visualizar
                </button>
                <a v-if="tcc.arquivo" :href="tcc.arquivo" target="_blank" rel="noopener noreferrer"
                  class="btn btn-sm btn-outline-danger">
                  <i class="fa-solid fa-file-pdf me-1"></i> Abrir PDF
                </a>
                <span v-else class="badge bg-warning text-dark align-self-center">Sem PDF</span>
              </div>
            </div>

            <form class="row g-2 align-items-end border-top pt-3 mt-3" @submit.prevent="enviarArquivo(tcc)">
              <div class="col-md">
                <label :for="`arquivo-${tcc.id}`" class="form-label small fw-semibold">
                  {{ tcc.arquivo ? 'Substituir PDF' : 'Enviar PDF' }}
                </label>
                <input :id="`arquivo-${tcc.id}`" class="form-control form-control-sm" type="file"
                  accept=".pdf,application/pdf" :disabled="uploadEmAndamento[tcc.id]"
                  @change="selecionarArquivo(tcc.id, $event)" />
              </div>
              <div class="col-md-auto d-grid">
                <button class="btn btn-sm btn-outline-primary" type="submit"
                  :disabled="!arquivosSelecionados[tcc.id] || uploadEmAndamento[tcc.id]">
                  <span v-if="uploadEmAndamento[tcc.id]" class="spinner-border spinner-border-sm me-1" role="status"
                    aria-hidden="true"></span>
                  <i v-else class="fa-solid fa-upload me-1"></i>
                  {{ uploadEmAndamento[tcc.id] ? 'Enviando...' : 'Enviar PDF' }}
                </button>
              </div>
              <div v-if="feedbackUpload[tcc.id]" class="col-12" :class="`text-${feedbackUpload[tcc.id].tipo}`"
                :role="feedbackUpload[tcc.id].tipo === 'danger' ? 'alert' : 'status'">
                {{ feedbackUpload[tcc.id].mensagem }}
              </div>
            </form>
          </div>
        </div>
      </div>
    </TransitionGroup>

    <!-- Toast flutuante ao alterar status -->
    <div v-if="toastMensagem" class="position-fixed bottom-0 end-0 p-3" style="z-index: 1080;">
      <div class="toast show align-items-center text-bg-success border-0 shadow">
        <div class="d-flex">
          <div class="toast-body">
            <i class="fa-solid fa-circle-check me-2"></i>{{ toastMensagem }}
          </div>
          <button type="button" class="btn-close btn-close-white me-2 m-auto" @click="toastMensagem = ''"></button>
        </div>
      </div>
    </div>

    <!-- Modal de leitura rápida do PDF -->
    <div v-if="pdfPreview" class="modal fade show d-block" tabindex="-1" role="dialog"
      style="background-color: rgba(0, 0, 0, 0.6);" @click.self="fecharPreviewPdf">
      <div class="modal-dialog modal-xl modal-dialog-centered">
        <div class="modal-content shadow-lg border-0">
          <div class="modal-header">
            <h5 class="modal-title text-truncate">
              <i class="fa-solid fa-file-pdf text-danger me-2"></i>{{ pdfPreview.titulo }}
            </h5>
            <div class="d-flex gap-2 ms-auto">
              <a :href="pdfPreview.urlOriginal" target="_blank" rel="noopener noreferrer"
                class="btn btn-sm btn-outline-secondary">
                <i class="fa-solid fa-up-right-from-square me-1"></i> Nova aba
              </a>
              <button type="button" class="btn-close" aria-label="Fechar" @click="fecharPreviewPdf"></button>
            </div>
          </div>
          <div class="modal-body p-0 d-flex align-items-center justify-content-center" style="height: 75vh;">
            <div v-if="carregandoPdf" class="text-center">
              <div class="spinner-border text-primary" role="status"></div>
              <p class="mt-2 text-muted small">Carregando documento...</p>
            </div>
            <div v-else-if="pdfPreview.erro" class="text-center p-4">
              <p class="text-muted mb-3">Não foi possível carregar a pré-visualização.</p>
              <a :href="pdfPreview.urlOriginal" target="_blank" rel="noopener noreferrer" class="btn btn-primary">
                Abrir PDF em nova aba
              </a>
            </div>
            <iframe v-else-if="pdfPreview.blobUrl" :src="pdfPreview.blobUrl" class="w-100 h-100 border-0"
              title="Visualizador de PDF"></iframe>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<!-- Animação dos cards -->
<style scoped>
.card-list-move,
.card-list-enter-active,
.card-list-leave-active {
  transition: all 0.25s ease;
}

.card-list-enter-from,
.card-list-leave-to {
  opacity: 0;
  transform: translateY(10px);
}
</style>