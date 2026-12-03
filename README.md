# Sistema de Gestão de TCCs (Front-end)

Aplicação front-end desenvolvida em **Vue.js 3** integrada à API REST em Django REST Framework fornecida para a disciplina **GAC116 - Programação Web** (Universidade Federal de Lavras — UFLA).

- **Repositório do Back-end utilizado:** [`ufla-prog-web/projeto-gestao-tccs`](https://github.com/ufla-prog-web/projeto-gestao-tccs)

## Integrantes

- Gabriel Aguiar Alves e Silva
- Marco Antonio Maia
- Ronan Gustavo Carleto

## Tecnologias Utilizadas

- **Vue.js 3** (`<script setup>`) + **Vite**
- **Vue Router 4** (navegação entre telas)
- **Axios** (comunicação HTTP e upload de PDFs via `multipart/form-data`)
- **Bootstrap 5** e **Font Awesome** (layout responsivo e ícones)

## Funcionalidades Implementadas

- [x] **Listagem e busca de TCCs:** Consulta integrada à API exibindo título, resumo, palavras-chave, discente, orientador, tipo, idioma e semestre de defesa.
- [x] **Filtros dinâmicos:** Busca textual por título/resumo e filtros por status e tipo de trabalho com transições animadas.
- [x] **Alteração rápida de status:** Atualização direta do status (`Em Elaboração`, `Enviado`, `Aprovado`, `Reprovado`) via `PATCH` na API com notificação visual (*toast*).
- [x] **Visualização de PDF:** Pré-visualização integrada em modal na própria tela (via `Blob`) e opção para abrir em nova aba.
- [x] **Upload de PDF:** Envio ou substituição do arquivo PDF em TCCs existentes.
- [x] **Cadastro de TCC:** Tela `/tccs/novo` com selects de alunos/professores e upload de PDF.
- [x] **Dashboard de Estatísticas:** Painel interativo consumindo `/api/tccs/estatisticas/`.
- [x] **Listagens auxiliares:** Alunos, professores, cursos, departamentos e unidades acadêmicas.

---

## Como Executar o Projeto (Passo a Passo)

Para que o sistema funcione, você precisa deixar **dois terminais abertos ao mesmo tempo**: um rodando o **Back-end (Django)** na porta `8000` e outro rodando o **Front-end (Vue)** na porta `5173`.

> **Atenção:** os comandos de ativação do ambiente virtual **diferem** entre Linux/macOS e Windows. Use a seção correspondente ao seu sistema.

### Parte 1: Subir o Back-end (API)

Entre na pasta do back-end (clone oficial **ou** a cópia local `infosDoTrabalho/projeto-gestao-tccs-main`):

```bash
git clone https://github.com/ufla-prog-web/projeto-gestao-tccs.git
cd projeto-gestao-tccs
```

#### Primeira vez (obrigatório, nesta ordem)

1. Crie o ambiente virtual:

   ```bash
   python -m venv venv
   ```

   > No Linux/Kali, se `python` não existir: `python3 -m venv venv`.

2. **Ative o venv** (sem isso o `pip` falha no Linux com *externally-managed-environment*):

   **Linux / macOS:**

   ```bash
   source venv/bin/activate
   ```

   **Windows (PowerShell):**

   ```powershell
   .\venv\Scripts\Activate.ps1
   ```

   **Windows (CMD):**

   ```cmd
   venv\Scripts\activate.bat
   ```

   O prompt deve mostrar `(venv)`.

3. Instale as dependências, crie o banco e popule os dados:

   ```bash
   pip install -r requirements.txt
   python manage.py migrate
   python load.py
   ```

4. Suba a API:

   ```bash
   python manage.py runserver
   ```

   A API fica em `http://127.0.0.1:8000/api/`. **Deixe este terminal aberto.**

#### Próximas vezes

Se o `venv` e o banco já existem, basta:

```bash
cd projeto-gestao-tccs   # ou infosDoTrabalho/projeto-gestao-tccs-main
source venv/bin/activate   # Windows: .\venv\Scripts\Activate.ps1
python manage.py runserver
```

Se aparecer erro de pacote faltando (`No module named 'rest_framework'`, etc.), rode de novo o bloco do passo 3 **com o venv ativo**.

---

### Parte 2: Subir o Front-end (Este Repositório)

**Pré-requisito:** Node.js versão `20.19+` ou `22+`.

1. Em um **segundo terminal**, entre no projeto e instale as dependências (só na primeira vez):

   ```bash
   git clone https://github.com/carlettoronan/gestao-tcc-vue.git
   cd gestao-tcc-vue
   npm install
   ```

2. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

3. Abra o navegador em **`http://localhost:5173/`**.

Os comandos `npm` são iguais no Linux e no Windows.

---

### Resumo rápido

| Etapa | Linux / macOS | Windows (PowerShell) |
|-------|---------------|----------------------|
| Ativar venv | `source venv/bin/activate` | `.\venv\Scripts\Activate.ps1` |
| Setup Django (1ª vez) | `pip install -r requirements.txt` → `python manage.py migrate` → `python load.py` | igual |
| Rodar API | `python manage.py runserver` | igual |
| Rodar Vue | `npm run dev` | igual |
