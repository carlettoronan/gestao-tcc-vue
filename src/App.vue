<template>
  <div class="min-vh-100 bg-light d-flex flex-column">
    <nav class="navbar navbar-expand-lg navbar-dark shadow-sm mb-4"
      style="background: linear-gradient(135deg, #0d6efd 0%, #084298 100%);">
      <div class="container">
        <router-link class="navbar-brand fw-bold d-flex align-items-center" to="/">
          <i class="fa-solid fa-graduation-cap me-2 fs-4"></i>
          <span>Gestão de TCCs — UFLA</span>
        </router-link>

        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav"
          aria-controls="navbarNav" aria-expanded="false" aria-label="Alternar navegação">
          <span class="navbar-toggler-icon"></span>
        </button>

        <div class="collapse navbar-collapse" id="navbarNav">
          <div class="navbar-nav ms-auto gap-1 align-items-lg-center">
            <router-link class="nav-link px-3 rounded" active-class="active bg-white bg-opacity-25 fw-semibold"
              exact-active-class="active bg-white bg-opacity-25 fw-semibold" to="/">
              <i class="fa-solid fa-list-check me-1"></i> TCCs
            </router-link>
            <router-link class="nav-link px-3 rounded" active-class="active bg-white bg-opacity-25 fw-semibold"
              to="/dashboard">
              <i class="fa-solid fa-chart-pie me-1"></i> Dashboard
            </router-link>

            <div class="nav-item dropdown">
              <a class="nav-link dropdown-toggle px-3 rounded" href="#" role="button" data-bs-toggle="dropdown"
                aria-expanded="false">
                <i class="fa-solid fa-building-columns me-1"></i> Acadêmico
              </a>
              <ul class="dropdown-menu dropdown-menu-end shadow-sm border-0">
                <li><router-link class="dropdown-item" to="/alunos"><i
                      class="fa-solid fa-user-graduate me-2 text-primary"></i>Alunos</router-link></li>
                <li><router-link class="dropdown-item" to="/professores"><i
                      class="fa-solid fa-chalkboard-user me-2 text-primary"></i>Professores</router-link></li>
                <li>
                  <hr class="dropdown-divider">
                </li>
                <li><router-link class="dropdown-item" to="/cursos"><i
                      class="fa-solid fa-book me-2 text-secondary"></i>Cursos</router-link></li>
                <li><router-link class="dropdown-item" to="/departamentos"><i
                      class="fa-solid fa-sitemap me-2 text-secondary"></i>Departamentos</router-link></li>
                <li><router-link class="dropdown-item" to="/unidades-academicas"><i
                      class="fa-solid fa-landmark me-2 text-secondary"></i>Unidades Acadêmicas</router-link></li>
              </ul>
            </div>

            <router-link class="btn btn-light text-primary fw-semibold btn-sm ms-lg-2 px-3" to="/tccs/novo">
              <i class="fa-solid fa-plus me-1"></i> Novo TCC
            </router-link>
          </div>
        </div>
      </div>
    </nav>

    <main class="container pb-5 flex-grow-1">
      <router-view v-slot="{ Component }">
        <Transition name="page-fade" mode="out-in">
          <component :is="Component" />
        </Transition>
      </router-view>
    </main>

    <footer class="bg-white border-top py-3 text-center text-muted small">
      <div class="container">
        GAC116 — Programação Web • Universidade Federal de Lavras (UFLA)
      </div>
    </footer>
  </div>
</template>

<style>
.page-fade-enter-active,
.page-fade-leave-active {
  transition: opacity 0.18s ease, transform 0.18s ease;
}

.page-fade-enter-from {
  opacity: 0;
  transform: translateY(6px);
}

.page-fade-leave-to {
  opacity: 0;
  transform: translateY(-6px);
}
</style>