```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Gbdelivery - Seu App de Delivery</title>
  <!-- Tailwind CSS via CDN -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Fonte Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link
    href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap"
    rel="stylesheet"
  />
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
          },
          colors: {
            brand: {
              50: '#fff1f2',
              100: '#ffe4e6',
              500: '#ea1d2c',
              600: '#d01523',
              700: '#b1101c',
            },
          },
        },
      },
    };
  </script>
  <style>
    body {
      font-family: 'Inter', sans-serif;
      -webkit-tap-highlight-color: transparent;
    }
    /* Custom scrollbar suave */
    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: #f1f5f9;
    }
    ::-webkit-scrollbar-thumb {
      background: #cbd5e1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94a3b8;
    }
    .no-scrollbar::-webkit-scrollbar {
      display: none;
    }
    .no-scrollbar {
      -ms-overflow-style: none;
      scrollbar-width: none;
    }
  </style>
</head>
<body class="bg-slate-50 text-slate-900 min-h-screen flex flex-col">

  <!-- Toast / Notificação Flutuante -->
  <div id="toast-container" class="fixed top-4 right-4 z-[100] flex flex-col gap-2 max-w-xs w-full pointer-events-none"></div>

  <!-- ================= TELA DE AUTENTICAÇÃO (LOGIN / CADASTRO) ================= -->
  <div id="auth-screen" class="min-h-screen flex items-center justify-center p-4 bg-gradient-to-br from-brand-50 via-white to-orange-50">
    <div class="w-full max-w-md bg-white rounded-3xl shadow-xl border border-slate-100 overflow-hidden">
      <!-- Topo da Marca -->
      <div class="bg-gradient-to-r from-brand-500 to-orange-500 p-7 text-center text-white">
        <div class="inline-flex items-center justify-center w-14 h-14 bg-white/20 backdrop-blur rounded-2xl mb-3 shadow-inner">
          <svg class="w-8 h-8 text-white" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
          </svg>
        </div>
        <h1 class="text-3xl font-extrabold tracking-tight">Gbdelivery</h1>
        <p class="text-white/90 text-sm mt-1">Lanchonetes, pizzarias e restaurantes perto de você</p>
      </div>

      <!-- Abas Login / Cadastre-se -->
      <div class="p-6 sm:p-8">
        <div class="grid grid-cols-2 bg-slate-100 p-1 rounded-2xl mb-6">
          <button
            id="tab-login"
            onclick="switchAuthTab('login')"
            class="py-2.5 text-sm font-semibold rounded-xl transition-all bg-white text-brand-600 shadow-sm"
          >
            Entrar
          </button>
          <button
            id="tab-register"
            onclick="switchAuthTab('register')"
            class="py-2.5 text-sm font-semibold rounded-xl transition-all text-slate-600 hover:text-slate-900"
          >
            Cadastre-se
          </button>
        </div>

        <!-- Formulário de Login -->
        <form id="login-form" onsubmit="handleLogin(event)" class="space-y-4">
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1.5">E-mail</label>
            <input
              type="email"
              id="login-email"
              required
              placeholder="seu@email.com"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1.5">Senha</label>
            <input
              type="password"
              id="login-password"
              required
              placeholder="••••••••"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
            />
          </div>
          <button
            type="submit"
            class="w-full bg-brand-500 hover:bg-brand-600 text-white font-semibold py-3.5 rounded-xl shadow-md shadow-brand-500/20 transition transform active:scale-[0.98]"
          >
            Entrar no Gbdelivery
          </button>

          <!-- Dica discreta para teste do Administrador -->
          <div class="mt-5 pt-5 border-t border-slate-100">
            <div class="bg-slate-50 border border-slate-200/80 rounded-2xl p-3.5 text-xs text-slate-600 flex flex-col gap-2">
              <div class="flex items-center justify-between">
                <span class="font-semibold text-slate-700">Acesso do Dono (Admin)</span>
                <button
                  type="button"
                  onclick="fillAdminCredentials()"
                  class="text-brand-600 hover:text-brand-700 font-semibold underline cursor-pointer"
                >
                  Preencher teste
                </button>
              </div>
              <p class="text-[11px] text-slate-500">
                E-mail: <code class="bg-slate-200/70 px-1.5 py-0.5 rounded text-slate-700">admin@gbdelivery.com</code> •
                Senha: <code class="bg-slate-200/70 px-1.5 py-0.5 rounded text-slate-700">admin123</code>
              </p>
            </div>
          </div>
        </form>

        <!-- Formulário de Cadastro (Sempre cria perfil CLIENTE) -->
        <form id="register-form" onsubmit="handleRegister(event)" class="space-y-4 hidden">
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1.5">Nome completo</label>
            <input
              type="text"
              id="reg-name"
              required
              placeholder="Ex: Maria Silva"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
            />
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1.5">E-mail</label>
            <input
              type="email"
              id="reg-email"
              required
              placeholder="seu@email.com"
              class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
            />
          </div>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3">
            <div>
              <label class="block text-sm font-medium text-slate-700 mb-1.5">Senha</label>
              <input
                type="password"
                id="reg-password"
                required
                minlength="4"
                placeholder="Mín. 4 caracteres"
                class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
              />
            </div>
            <div>
              <label class="block text-sm font-medium text-slate-700 mb-1.5">Confirmar senha</label>
              <input
                type="password"
                id="reg-confirm"
                required
                minlength="4"
                placeholder="Repita a senha"
                class="w-full px-4 py-3 rounded-xl border border-slate-200 focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 transition text-sm"
              />
            </div>
          </div>
          <button
            type="submit"
            class="w-full bg-brand-500 hover:bg-brand-600 text-white font-semibold py-3.5 rounded-xl shadow-md shadow-brand-500/20 transition transform active:scale-[0.98]"
          >
            Criar minha conta grátis
          </button>
          <p class="text-[11px] text-center text-slate-500">
            Contas criadas aqui entram como <strong>Cliente</strong> e não têm acesso ao painel administrativo.
          </p>
        </form>
      </div>
    </div>
  </div>

  <!-- ================= APLICATIVO PRINCIPAL ================= -->
  <div id="app-screen" class="hidden flex-1 flex flex-col">
    <!-- Cabeçalho Fixo -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur border-b border-slate-200/80">
      <div class="max-w-7xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-3">
        <!-- Logo -->
        <button onclick="navigateTo('home')" class="flex items-center gap-2.5 shrink-0 focus:outline-none">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-brand-500 to-orange-500 flex items-center justify-center text-white shadow-sm">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M16 11V7a4 4 0 00-8 0v4M5 9h14l1 12H4L5 9z" />
            </svg>
          </div>
          <span class="text-xl font-extrabold tracking-tight text-slate-900">Gb<span class="text-brand-500">delivery</span></span>
        </button>

        <!-- Navegação Desktop -->
        <nav class="hidden md:flex items-center gap-1 bg-slate-100 p-1 rounded-2xl">
          <button
            id="nav-home-desktop"
            onclick="navigateTo('home')"
            class="px-4 py-2 rounded-xl text-sm font-semibold transition bg-white text-brand-600 shadow-sm"
          >
            Início
          </button>
          <button
            id="nav-orders-desktop"
            onclick="navigateTo('orders')"
            class="px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:text-slate-900"
          >
            Meus Pedidos
          </button>
          <!-- Botão do Painel Admin (Oculto para Clientes) -->
          <button
            id="nav-admin-desktop"
            onclick="navigateTo('admin')"
            class="hidden px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:text-slate-900 flex items-center gap-1.5"
          >
            <svg class="w-4 h-4 text-amber-500" fill="currentColor" viewBox="0 0 20 20">
              <path fill-rule="evenodd" d="M11.49 3.17c-.38-1.56-2.6-1.56-2.98 0a1.532 1.532 0 01-2.286.948c-1.372-.836-2.942.734-2.106 2.106.54.886.061 2.042-.947 2.287-1.561.379-1.561 2.6 0 2.978a1.532 1.532 0 01.947 2.287c-.836 1.372.734 2.942 2.106 2.106a1.532 1.532 0 012.287.947c.379 1.561 2.6 1.561 2.978 0a1.533 1.533 0 012.287-.947c1.372.836 2.942-.734 2.106-2.106a1.533 1.533 0 01.947-2.287c1.561-.379 1.561-2.6 0-2.978a1.532 1.532 0 01-.947-2.287c.836-1.372-.734-2.942-2.106-2.106a1.532 1.532 0 01-2.287-.947zM10 13a3 3 0 100-6 3 3 0 000 6z" clip-rule="evenodd" />
            </svg>
            Painel Admin
          </button>
        </nav>

        <!-- Ações do Usuário -->
        <div class="flex items-center gap-2 sm:gap-3">
          <!-- Botão Carrinho -->
          <button
            onclick="openCart()"
            class="relative flex items-center gap-2 bg-brand-50 hover:bg-brand-100 text-brand-600 px-3 sm:px-4 py-2 rounded-xl font-semibold text-sm transition"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 3h2l.4 2M7 13h10l4-8H5.4M7 13L5.4 5M7 13l-2.293 2.293c-.63.63-.184 1.707.707 1.707H17m0 0a2 2 0 100 4 2 2 0 000-4zm-8 2a2 2 0 11-4 0 2 2 0 014 0z" />
            </svg>
            <span id="cart-total-header" class="hidden sm:inline">R$ 0,00</span>
            <span
              id="cart-badge"
              class="absolute -top-1.5 -right-1.5 bg-brand-500 text-white text-[11px] font-bold w-5 h-5 rounded-full flex items-center justify-center shadow"
            >
              0
            </span>
          </button>

          <!-- Info Usuário + Sair -->
          <div class="flex items-center gap-2 pl-2 border-l border-slate-200">
            <div class="hidden sm:flex flex-col text-right leading-tight">
              <span id="user-display-name" class="text-sm font-semibold text-slate-800 max-w-[130px] truncate">Usuário</span>
              <span id="user-display-role" class="text-[11px] font-medium text-slate-500">Cliente</span>
            </div>
            <button
              onclick="handleLogout()"
              title="Sair da conta"
              class="p-2 rounded-xl text-slate-500 hover:text-brand-600 hover:bg-brand-50 transition"
            >
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M17 16l4-4m0 0l-4-4m4 4H7m6 4v1a3 3 0 01-3 3H6a3 3 0 01-3-3V7a3 3 0 013-3h4a3 3 0 013 3v1" />
              </svg>
            </button>
          </div>
        </div>
      </div>
    </header>

    <!-- Conteúdo Principal -->
    <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 pb-24 md:pb-10">

      <!-- ============ ABA: INÍCIO (LOJAS E BUSCA) ============ -->
      <section id="view-home" class="space-y-6">
        <!-- Banner de Boas-vindas + Busca -->
        <div class="bg-gradient-to-r from-brand-500 via-brand-600 to-orange-500 rounded-3xl p-6 sm:p-8 text-white shadow-lg shadow-brand-500/15 relative overflow-hidden">
          <div class="absolute -right-8 -top-8 w-44 h-44 bg-white/10 rounded-full blur-2xl pointer-events-none"></div>
          <div class="relative z-10 max-w-2xl">
            <h2 class="text-2xl sm:text-3xl font-extrabold tracking-tight">
              Fome de quê hoje?
            </h2>
            <p class="text-white/90 text-sm sm:text-base mt-1 mb-5">
              Peça nas melhores lanchonetes, pizzarias e restaurantes com entrega rápida.
            </p>
            <!-- Barra de Busca -->
            <div class="relative">
              <svg class="w-5 h-5 text-slate-400 absolute left-4 top-1/2 -translate-y-1/2" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z" />
              </svg>
              <input
                type="text"
                id="search-input"
                oninput="renderStores()"
                placeholder="Buscar loja, lanche, pizza ou prato..."
                class="w-full pl-12 pr-4 py-3.5 rounded-2xl bg-white text-slate-800 placeholder-slate-400 shadow-md focus:outline-none focus:ring-2 focus:ring-white/60 text-sm sm:text-base"
              />
            </div>
          </div>
        </div>

        <!-- Filtros por Categoria -->
        <div class="flex items-center gap-2.5 overflow-x-auto no-scrollbar pb-1">
          <button onclick="setCategoryFilter('Todos')" data-cat="Todos" class="cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-brand-500 text-white shadow-sm">
            🍽️ Todos
          </button>
          <button onclick="setCategoryFilter('Lanchonete')" data-cat="Lanchonete" class="cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-white text-slate-700 border border-slate-200 hover:border-brand-300">
            🍔 Lanchonetes
          </button>
          <button onclick="setCategoryFilter('Pizzaria')" data-cat="Pizzaria" class="cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-white text-slate-700 border border-slate-200 hover:border-brand-300">
            🍕 Pizzarias
          </button>
          <button onclick="setCategoryFilter('Restaurante')" data-cat="Restaurante" class="cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-white text-slate-700 border border-slate-200 hover:border-brand-300">
            🍛 Restaurantes
          </button>
        </div>

        <!-- Título da Seção -->
        <div class="flex items-center justify-between">
          <h3 class="text-lg sm:text-xl font-bold text-slate-900">
            Estabelecimentos disponíveis
          </h3>
          <span id="stores-count" class="text-sm text-slate-500 font-medium">0 lojas</span>
        </div>

        <!-- Grid de Estabelecimentos -->
        <div id="stores-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <!-- Renderizado via JS -->
        </div>

        <!-- Estado Vazio -->
        <div id="stores-empty" class="hidden text-center py-16 bg-white rounded-3xl border border-dashed border-slate-300">
          <div class="text-5xl mb-3">🔍</div>
          <h4 class="text-lg font-bold text-slate-800">Nenhum estabelecimento encontrado</h4>
          <p class="text-sm text-slate-500 mt-1">Tente limpar a busca ou escolher outra categoria.</p>
        </div>
      </section>

      <!-- ============ ABA: MEUS PEDIDOS ============ -->
      <section id="view-orders" class="hidden space-y-6">
        <div>
          <h2 class="text-2xl font-extrabold text-slate-900">Meus Pedidos</h2>
          <p class="text-sm text-slate-500 mt-1">Acompanhe o histórico e o status dos seus pedidos no Gbdelivery.</p>
        </div>
        <div id="orders-list" class="space-y-4">
          <!-- Renderizado via JS -->
        </div>
        <div id="orders-empty" class="hidden text-center py-16 bg-white rounded-3xl border border-dashed border-slate-300">
          <div class="text-5xl mb-3">🛍️</div>
          <h4 class="text-lg font-bold text-slate-800">Você ainda não fez pedidos</h4>
          <p class="text-sm text-slate-500 mt-1 mb-4">Escolha seu prato favorito e faça seu primeiro pedido agora!</p>
          <button onclick="navigateTo('home')" class="bg-brand-500 hover:bg-brand-600 text-white px-5 py-2.5 rounded-xl font-semibold text-sm transition">
            Explorar lojas
          </button>
        </div>
      </section>

      <!-- ============ ABA: PAINEL ADMINISTRADOR (EXCLUSIVO ADMIN) ============ -->
      <section id="view-admin" class="hidden space-y-6">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 bg-white p-6 rounded-3xl border border-slate-200 shadow-sm">
          <div>
            <div class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full bg-amber-100 text-amber-800 text-xs font-bold mb-2">
              <svg class="w-3.5 h-3.5" fill="currentColor" viewBox="0 0 20 20">
                <path fill-rule="evenodd" d="M2.166 4.999A11.954 11.954 0 0010 1.944 11.954 11.954 0 0017.834 5c.11.65.166 1.32.166 2.001 0 5.225-3.34 9.67-8 11.317C5.34 16.67 2 12.225 2 7c0-.682.057-1.35.166-2.001zm11.541 3.708a1 1 0 00-1.414-1.414L9 10.586 7.707 9.293a1 1 0 00-1.414 1.414l2 2a1 1 0 001.414 0l4-4z" clip-rule="evenodd" />
              </svg>
              Área Exclusiva do Administrador
            </div>
            <h2 class="text-2xl font-extrabold text-slate-900">Painel de Gerenciamento</h2>
            <p class="text-sm text-slate-500 mt-0.5">Adicione, edite ou remova lanchonetes, pizzarias, restaurantes e seus cardápios.</p>
          </div>
          <button
            onclick="openStoreFormModal()"
            class="bg-brand-500 hover:bg-brand-600 text-white px-5 py-3 rounded-2xl font-semibold text-sm shadow-md shadow-brand-500/20 flex items-center justify-center gap-2 transition shrink-0"
          >
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
            </svg>
            Novo Estabelecimento
          </button>
        </div>

        <!-- Lista de Estabelecimentos (Admin) -->
        <div id="admin-stores-list" class="grid grid-cols-1 lg:grid-cols-2 gap-5">
          <!-- Renderizado via JS -->
        </div>
      </section>
    </main>

    <!-- Navegação Inferior Mobile -->
    <nav class="md:hidden fixed bottom-0 left-0 right-0 z-40 bg-white border-t border-slate-200 px-2 py-2 flex items-center justify-around shadow-[0_-4px_20px_rgba(0,0,0,0.05)]">
      <button id="nav-home-mobile" onclick="navigateTo('home')" class="flex flex-col items-center gap-1 px-4 py-1 text-brand-600">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M3 12l2-2m0 0l7-7 7 7M5 10v10a1 1 0 001 1h3m10-11l2 2m-2-2v10a1 1 0 01-1 1h-3m-6 0a1 1 0 001-1v-4a1 1 0 011-1h2a1 1 0 011 1v4a1 1 0 001 1m-6 0h6" />
        </svg>
        <span class="text-[11px] font-semibold">Início</span>
      </button>
      <button id="nav-orders-mobile" onclick="navigateTo('orders')" class="flex flex-col items-center gap-1 px-4 py-1 text-slate-500">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M9 5H7a2 2 0 00-2 2v12a2 2 0 002 2h10a2 2 0 002-2V7a2 2 0 00-2-2h-2M9 5a2 2 0 002 2h2a2 2 0 002-2M9 5a2 2 0 012-2h2a2 2 0 012 2" />
        </svg>
        <span class="text-[11px] font-semibold">Pedidos</span>
      </button>
      <!-- Botão Admin Mobile (Oculto para Clientes) -->
      <button id="nav-admin-mobile" onclick="navigateTo('admin')" class="hidden flex flex-col items-center gap-1 px-4 py-1 text-slate-500">
        <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
          <path stroke-linecap="round" stroke-linejoin="round" d="M10.325 4.317c.426-1.756 2.924-1.756 3.35 0a1.724 1.724 0 002.573 1.066c1.543-.94 3.31.826 2.37 2.37a1.724 1.724 0 001.065 2.572c1.756.426 1.756 2.924 0 3.35a1.724 1.724 0 00-1.066 2.573c.94 1.543-.826 3.31-2.37 2.37a1.724 1.724 0 00-2.572 1.065c-.426 1.756-2.924 1.756-3.35 0a1.724 1.724 0 00-2.573-1.066c-1.543.94-3.31-.826-2.37-2.37a1.724 1.724 0 00-1.065-2.572c-1.756-.426-1.756-2.924 0-3.35a1.724 1.724 0 001.066-2.573c-.94-1.543.826-3.31 2.37-2.37.996.608 2.296.07 2.572-1.065z" />
          <path stroke-linecap="round" stroke-linejoin="round" d="M15 12a3 3 0 11-6 0 3 3 0 016 0z" />
        </svg>
        <span class="text-[11px] font-semibold">Admin</span>
      </button>
    </nav>
  </div>

  <!-- ================= MODAL: CARDÁPIO DO ESTABELECIMENTO ================= -->
  <div id="menu-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-0 sm:p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white w-full sm:max-w-2xl h-full sm:h-auto sm:max-h-[90vh] sm:rounded-3xl flex flex-col overflow-hidden shadow-2xl">
      <!-- Cabeçalho do Cardápio -->
      <div id="menu-modal-header" class="relative p-6 text-white bg-gradient-to-r from-brand-500 to-orange-500 shrink-0">
        <button onclick="closeMenuModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-black/25 hover:bg-black/40 text-white flex items-center justify-center transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
        <div class="flex items-center gap-4">
          <div id="menu-store-icon" class="w-16 h-16 rounded-2xl bg-white/20 backdrop-blur flex items-center justify-center text-4xl shrink-0 overflow-hidden shadow">
            🍔
          </div>
          <div>
            <span id="menu-store-category" class="inline-block text-[11px] font-bold uppercase tracking-wider bg-white/20 px-2.5 py-0.5 rounded-full mb-1">Categoria</span>
            <h3 id="menu-store-name" class="text-2xl font-extrabold leading-tight">Nome da Loja</h3>
            <p id="menu-store-meta" class="text-xs sm:text-sm text-white/90 mt-1">30-40 min • Entrega R$ 5,00</p>
          </div>
        </div>
      </div>

      <!-- Lista de Produtos -->
      <div id="menu-products-list" class="flex-1 overflow-y-auto p-5 sm:p-6 space-y-3 bg-slate-50">
        <!-- Renderizado via JS -->
      </div>
    </div>
  </div>

  <!-- ================= MODAL / DRAWER: CARRINHO E CHECKOUT ================= -->
  <div id="cart-modal" class="fixed inset-0 z-50 hidden justify-end bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white w-full max-w-md h-full flex flex-col shadow-2xl">
      <!-- Topo Carrinho -->
      <div class="p-5 border-b border-slate-200 flex items-center justify-between">
        <div>
          <h3 class="text-lg font-extrabold text-slate-900">Seu Carrinho</h3>
          <p id="cart-store-label" class="text-xs text-slate-500">Nenhum item adicionado</p>
        </div>
        <button onclick="closeCart()" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <!-- Conteúdo do Carrinho -->
      <div id="cart-body" class="flex-1 overflow-y-auto p-5 space-y-5">
        <div id="cart-items-list" class="space-y-3"></div>

        <!-- Estado Vazio -->
        <div id="cart-empty-state" class="text-center py-16">
          <div class="text-5xl mb-3">🛒</div>
          <p class="font-bold text-slate-700">Seu carrinho está vazio</p>
          <p class="text-sm text-slate-500 mt-1">Adicione itens deliciosos de uma loja para continuar.</p>
        </div>

        <!-- Formulário de Entrega e Pagamento -->
        <form id="checkout-form" onsubmit="handleCheckout(event)" class="hidden space-y-4 pt-4 border-t border-slate-200">
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Endereço de entrega</label>
            <textarea
              id="checkout-address"
              required
              rows="2"
              placeholder="Rua, número, bairro e ponto de referência..."
              class="w-full px-3.5 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500"
            ></textarea>
          </div>
          <div>
            <label class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1.5">Forma de pagamento</label>
            <div class="grid grid-cols-3 gap-2">
              <label class="cursor-pointer">
                <input type="radio" name="payment" value="Pix" checked class="peer sr-only" />
                <div class="py-2.5 text-center rounded-xl border border-slate-200 text-xs font-semibold text-slate-700 peer-checked:border-brand-500 peer-checked:bg-brand-50 peer-checked:text-brand-600 transition">
                  💠 Pix
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="payment" value="Cartão" class="peer sr-only" />
                <div class="py-2.5 text-center rounded-xl border border-slate-200 text-xs font-semibold text-slate-700 peer-checked:border-brand-500 peer-checked:bg-brand-50 peer-checked:text-brand-600 transition">
                  💳 Cartão
                </div>
              </label>
              <label class="cursor-pointer">
                <input type="radio" name="payment" value="Dinheiro" class="peer sr-only" />
                <div class="py-2.5 text-center rounded-xl border border-slate-200 text-xs font-semibold text-slate-700 peer-checked:border-brand-500 peer-checked:bg-brand-50 peer-checked:text-brand-600 transition">
                  💵 Dinheiro
                </div>
              </label>
            </div>
          </div>

          <!-- Resumo de Valores -->
          <div class="bg-slate-50 rounded-2xl p-4 space-y-2 text-sm">
            <div class="flex justify-between text-slate-600">
              <span>Subtotal</span>
              <span id="cart-subtotal">R$ 0,00</span>
            </div>
            <div class="flex justify-between text-slate-600">
              <span>Taxa de entrega</span>
              <span id="cart-delivery-fee">R$ 0,00</span>
            </div>
            <div class="flex justify-between font-extrabold text-base text-slate-900 pt-2 border-t border-slate-200">
              <span>Total</span>
              <span id="cart-total">R$ 0,00</span>
            </div>
          </div>

          <button
            type="submit"
            class="w-full bg-brand-500 hover:bg-brand-600 text-white font-bold py-3.5 rounded-2xl shadow-lg shadow-brand-500/25 transition active:scale-[0.98]"
          >
            Confirmar e Fazer Pedido
          </button>
        </form>
      </div>
    </div>
  </div>

  <!-- ================= MODAL ADMIN: ADICIONAR / EDITAR ESTABELECIMENTO ================= -->
  <div id="admin-store-modal" class="fixed inset-0 z-50 hidden items-center justify-center p-4 bg-slate-900/60 backdrop-blur-sm">
    <div class="bg-white w-full max-w-2xl max-h-[92vh] rounded-3xl flex flex-col overflow-hidden shadow-2xl">
      <div class="p-5 border-b border-slate-200 flex items-center justify-between">
        <h3 id="admin-modal-title" class="text-lg font-extrabold text-slate-900">Novo Estabelecimento</h3>
        <button onclick="closeStoreFormModal()" class="p-2 rounded-xl hover:bg-slate-100 text-slate-500">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <form id="admin-store-form" onsubmit="saveStore(event)" class="flex-1 overflow-y-auto p-5 sm:p-6 space-y-5">
        <input type="hidden" id="edit-store-id" />

        <div class="grid grid-cols-1 sm:grid-cols-2 gap-4">
          <div class="sm:col-span-2">
            <label class="block text-sm font-medium text-slate-700 mb-1">Nome do estabelecimento</label>
            <input type="text" id="store-name" required placeholder="Ex: Burger da Esquina" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500" />
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1">Categoria</label>
            <select id="store-category" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500 bg-white">
              <option value="Lanchonete">🍔 Lanchonete</option>
              <option value="Pizzaria">🍕 Pizzaria</option>
              <option value="Restaurante">🍛 Restaurante</option>
            </select>
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1">Ícone (Emoji) ou URL da imagem</label>
            <input type="text" id="store-image" placeholder="Ex: 🍔 ou https://..." class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500" />
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1">Tempo estimado</label>
            <input type="text" id="store-time" required placeholder="Ex: 30-45 min" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500" />
          </div>
          <div>
            <label class="block text-sm font-medium text-slate-700 mb-1">Taxa de entrega (R$)</label>
            <input type="number" step="0.01" min="0" id="store-fee" required placeholder="5.00" class="w-full px-4 py-2.5 rounded-xl border border-slate-200 text-sm focus:outline-none focus:ring-2 focus:ring-brand-500/30 focus:border-brand-500" />
          </div>
        </div>

        <!-- Gerenciador de Produtos do Cardápio -->
        <div class="pt-4 border-t border-slate-200 space-y-3">
          <div class="flex items-center justify-between">
            <h4 class="text-sm font-bold text-slate-900">Itens do Cardápio</h4>
            <span class="text-xs text-slate-500">Adicione os produtos desta loja</span>
          </div>

          <!-- Adicionar novo item -->
          <div class="bg-slate-50 p-3.5 rounded-2xl border border-slate-200 space-y-2.5">
            <div class="grid grid-cols-1 sm:grid-cols-3 gap-2">
              <input type="text" id="temp-prod-name" placeholder="Nome do prato" class="sm:col-span-2 px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:border-brand-500" />
              <input type="number" step="0.01" min="0" id="temp-prod-price" placeholder="Preço (R$)" class="px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:border-brand-500" />
            </div>
            <div class="flex flex-col sm:flex-row gap-2">
              <input type="text" id="temp-prod-desc" placeholder="Descrição curta do item..." class="flex-1 px-3 py-2 rounded-xl border border-slate-200 text-sm bg-white focus:outline-none focus:border-brand-500" />
              <button
                type="button"
                onclick="addTempProduct()"
                class="bg-slate-900 hover:bg-slate-800 text-white px-4 py-2 rounded-xl text-sm font-semibold transition shrink-0"
              >
                + Adicionar item
              </button>
            </div>
          </div>

          <!-- Lista de produtos já adicionados -->
          <div id="temp-products-list" class="space-y-2"></div>
        </div>

        <div class="flex justify-end gap-3 pt-4 border-t border-slate-200">
          <button type="button" onclick="closeStoreFormModal()" class="px-5 py-2.5 rounded-xl text-sm font-semibold text-slate-600 hover:bg-slate-100 transition">
            Cancelar
          </button>
          <button type="submit" class="px-6 py-2.5 rounded-xl text-sm font-bold bg-brand-500 hover:bg-brand-600 text-white shadow-md shadow-brand-500/20 transition">
            Salvar Estabelecimento
          </button>
        </div>
      </form>
    </div>
  </div>

  <!-- ================= SCRIPT DO APLICATIVO ================= -->
  <script>
    // ================= CONFIGURAÇÕES & CHAVES LOCALSTORAGE =================
    const STORAGE_KEYS = {
      USERS: 'gbdelivery_users',
      SESSION: 'gbdelivery_session',
      STORES: 'gbdelivery_stores',
      ORDERS: 'gbdelivery_orders',
    };

    const ADMIN_CREDENTIALS = {
      email: 'admin@gbdelivery.com',
      password: 'admin123',
      name: 'Administrador Gbdelivery',
      role: 'admin',
    };

    // Dados iniciais (seed) caso seja o primeiro acesso
    const SEED_STORES = [
      {
        id: 'store-1',
        name: 'Burger Prime Gb',
        category: 'Lanchonete',
        time: '25-35 min',
        deliveryFee: 5.00,
        image: '🍔',
        menu: [
          { id: 'p1', name: 'X-Tudo Artesanal', description: 'Blend 180g, queijo cheddar, bacon crocante, ovo, alface, tomate e molho especial.', price: 28.90 },
          { id: 'p2', name: 'Smash Duplo', description: 'Dois smash burgers de 90g, dobro de cheddar e cebola caramelizada no pão brioche.', price: 24.50 },
          { id: 'p3', name: 'Batata Rústica com Cheddar', description: 'Porção generosa de batata crocante com creme de cheddar e bacon.', price: 18.00 },
        ],
      },
      {
        id: 'store-2',
        name: 'Pizzaria Bella Massa',
        category: 'Pizzaria',
        time: '35-50 min',
        deliveryFee: 7.00,
        image: '🍕',
        menu: [
          { id: 'p4', name: 'Pizza Calabresa Grande', description: 'Molho de tomate artesanal, mussarela, calabresa fatiada, cebola e orégano (8 fatias).', price: 49.90 },
          { id: 'p5', name: 'Pizza Frango com Catupiry', description: 'Frango desfiado temperado coberto com Catupiry original cremoso.', price: 54.90 },
          { id: 'p6', name: 'Refrigerante Guaraná 2L', description: 'Geladinho para acompanhar sua pizza.', price: 12.00 },
        ],
      },
      {
        id: 'store-3',
        name: 'Restaurante Sabor da Casa',
        category: 'Restaurante',
        time: '30-45 min',
        deliveryFee: 4.50,
        image: '🍛',
        menu: [
          { id: 'p7', name: 'Prato Feito Picanha', description: 'Arroz soltinho, feijão caseiro, batata frita, farofa e bife de picanha na chapa.', price: 32.00 },
          { id: 'p8', name: 'Parmegiana de Frango', description: 'Filé de frango empanado ao molho sugo com queijo gratinado, arroz e fritas.', price: 29.50 },
          { id: 'p9', name: 'Suco Natural de Laranja 500ml', description: 'Feito na hora, sem conservantes.', price: 9.00 },
        ],
      },
    ];

    // ================= ESTADO EM MEMÓRIA =================
    let currentUser = null;
    let stores = [];
    let orders = [];
    let cart = []; // [{ storeId, storeName, deliveryFee, productId, name, price, qty }]
    let currentCategory = 'Todos';
    let tempProducts = [];

    // ================= UTILITÁRIOS =================
    function formatBRL(value) {
      return Number(value || 0).toLocaleString('pt-BR', { style: 'currency', currency: 'BRL' });
    }

    function showToast(message, type = 'success') {
      const container = document.getElementById('toast-container');
      const toast = document.createElement('div');
      const bg = type === 'error' ? 'bg-red-600' : type === 'info' ? 'bg-slate-800' : 'bg-emerald-600';
      toast.className = `${bg} text-white px-4 py-3 rounded-2xl shadow-lg text-sm font-medium pointer-events-auto transition-all duration-300 opacity-0 translate-y-[-8px]`;
      toast.textContent = message;
      container.appendChild(toast);
      requestAnimationFrame(() => {
        toast.classList.remove('opacity-0', 'translate-y-[-8px]');
      });
      setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-[-8px]');
        setTimeout(() => toast.remove(), 300);
      }, 3000);
    }

    function loadData() {
      const savedStores = localStorage.getItem(STORAGE_KEYS.STORES);
      if (savedStores) {
        stores = JSON.parse(savedStores);
      } else {
        stores = SEED_STORES;
        localStorage.setItem(STORAGE_KEYS.STORES, JSON.stringify(stores));
      }

      const savedOrders = localStorage.getItem(STORAGE_KEYS.ORDERS);
      orders = savedOrders ? JSON.parse(savedOrders) : [];

      const savedSession = localStorage.getItem(STORAGE_KEYS.SESSION);
      currentUser = savedSession ? JSON.parse(savedSession) : null;
    }

    function isImageUrl(str) {
      return typeof str === 'string' && (str.startsWith('http://') || str.startsWith('https://'));
    }

    function renderStoreVisual(image, sizeClass = 'text-4xl') {
      if (isImageUrl(image)) {
        return `<img src="${image}" alt="Logo" class="w-full h-full object-cover" onerror="this.outerHTML='<span class=\\'${sizeClass}\\'>🍽️</span>'" />`;
      }
      return `<span class="${sizeClass}">${image || '🍽️'}</span>`;
    }

    // ================= AUTENTICAÇÃO =================
    function switchAuthTab(tab) {
      const loginForm = document.getElementById('login-form');
      const regForm = document.getElementById('register-form');
      const tabLogin = document.getElementById('tab-login');
      const tabReg = document.getElementById('tab-register');

      if (tab === 'login') {
        loginForm.classList.remove('hidden');
        regForm.classList.add('hidden');
        tabLogin.className = 'py-2.5 text-sm font-semibold rounded-xl transition-all bg-white text-brand-600 shadow-sm';
        tabReg.className = 'py-2.5 text-sm font-semibold rounded-xl transition-all text-slate-600 hover:text-slate-900';
      } else {
        loginForm.classList.add('hidden');
        regForm.classList.remove('hidden');
        tabReg.className = 'py-2.5 text-sm font-semibold rounded-xl transition-all bg-white text-brand-600 shadow-sm';
        tabLogin.className = 'py-2.5 text-sm font-semibold rounded-xl transition-all text-slate-600 hover:text-slate-900';
      }
    }

    function fillAdminCredentials() {
      document.getElementById('login-email').value = ADMIN_CREDENTIALS.email;
      document.getElementById('login-password').value = ADMIN_CREDENTIALS.password;
      showToast('Credenciais de Admin preenchidas!', 'info');
    }

    function handleLogin(e) {
      e.preventDefault();
      const email = document.getElementById('login-email').value.trim().toLowerCase();
      const password = document.getElementById('login-password').value;

      // Verifica se é o Administrador
      if (email === ADMIN_CREDENTIALS.email && password === ADMIN_CREDENTIALS.password) {
        currentUser = { name: ADMIN_CREDENTIALS.name, email: ADMIN_CREDENTIALS.email, role: 'admin' };
        localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
        showToast('Bem-vindo, Administrador!');
        initAppView();
        return;
      }

      // Verifica usuários clientes cadastrados
      const users = JSON.parse(localStorage.getItem(STORAGE_KEYS.USERS) || '[]');
      const found = users.find((u) => u.email === email && u.password === password);
      if (!found) {
        showToast('E-mail ou senha incorretos.', 'error');
        return;
      }

      currentUser = { name: found.name, email: found.email, role: 'cliente' };
      localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
      showToast(`Olá, ${found.name}!`);
      initAppView();
    }

    function handleRegister(e) {
      e.preventDefault();
      const name = document.getElementById('reg-name').value.trim();
      const email = document.getElementById('reg-email').value.trim().toLowerCase();
      const password = document.getElementById('reg-password').value;
      const confirm = document.getElementById('reg-confirm').value;

      if (password !== confirm) {
        showToast('As senhas não coincidem.', 'error');
        return;
      }
      if (email === ADMIN_CREDENTIALS.email) {
        showToast('Este e-mail é reservado.', 'error');
        return;
      }

      const users = JSON.parse(localStorage.getItem(STORAGE_KEYS.USERS) || '[]');
      if (users.some((u) => u.email === email)) {
        showToast('Já existe uma conta com este e-mail.', 'error');
        return;
      }

      // Sempre salvo como perfil CLIENTE
      const newUser = { name, email, password, role: 'cliente' };
      users.push(newUser);
      localStorage.setItem(STORAGE_KEYS.USERS, JSON.stringify(users));

      currentUser = { name: newUser.name, email: newUser.email, role: 'cliente' };
      localStorage.setItem(STORAGE_KEYS.SESSION, JSON.stringify(currentUser));
      showToast('Conta criada com sucesso!');
      initAppView();
    }

    function handleLogout() {
      currentUser = null;
      cart = [];
      localStorage.removeItem(STORAGE_KEYS.SESSION);
      document.getElementById('app-screen').classList.add('hidden');
      document.getElementById('auth-screen').classList.remove('hidden');
      document.getElementById('login-form').reset();
      document.getElementById('register-form').reset();
      showToast('Você saiu da sua conta.', 'info');
    }

    // ================= INICIALIZAÇÃO & NAVEGAÇÃO =================
    function initAppView() {
      if (!currentUser) {
        document.getElementById('auth-screen').classList.remove('hidden');
        document.getElementById('app-screen').classList.add('hidden');
        return;
      }

      document.getElementById('auth-screen').classList.add('hidden');
      document.getElementById('app-screen').classList.remove('hidden');

      document.getElementById('user-display-name').textContent = currentUser.name;
      document.getElementById('user-display-role').textContent = currentUser.role === 'admin' ? 'Administrador' : 'Cliente';

      // Controle de visibilidade do Painel Admin (EXCLUSIVO ADMIN)
      const adminDesktop = document.getElementById('nav-admin-desktop');
      const adminMobile = document.getElementById('nav-admin-mobile');
      if (currentUser.role === 'admin') {
        adminDesktop.classList.remove('hidden');
        adminMobile.classList.remove('hidden');
      } else {
        adminDesktop.classList.add('hidden');
        adminMobile.classList.add('hidden');
      }

      updateCartUI();
      renderStores();
      navigateTo('home');
    }

    function navigateTo(view) {
      // Bloqueio extra de segurança no JS: cliente nunca acessa view-admin
      if (view === 'admin' && (!currentUser || currentUser.role !== 'admin')) {
        showToast('Acesso negado! Área exclusiva do administrador.', 'error');
        return;
      }

      ['home', 'orders', 'admin'].forEach((v) => {
        document.getElementById(`view-${v}`).classList.add('hidden');
        const btnD = document.getElementById(`nav-${v}-desktop`);
        const btnM = document.getElementById(`nav-${v}-mobile`);
        if (btnD) {
          btnD.className = btnD.id === 'nav-admin-desktop' && currentUser?.role !== 'admin'
            ? 'hidden'
            : 'px-4 py-2 rounded-xl text-sm font-semibold transition text-slate-600 hover:text-slate-900 flex items-center gap-1.5';
        }
        if (btnM && !btnM.classList.contains('hidden')) {
          btnM.className = 'flex flex-col items-center gap-1 px-4 py-1 text-slate-500';
        }
      });

      document.getElementById(`view-${view}`).classList.remove('hidden');
      const activeD = document.getElementById(`nav-${view}-desktop`);
      if (activeD) {
        activeD.className = 'px-4 py-2 rounded-xl text-sm font-semibold transition bg-white text-brand-600 shadow-sm flex items-center gap-1.5';
      }
      const activeM = document.getElementById(`nav-${view}-mobile`);
      if (activeM) {
        activeM.className = 'flex flex-col items-center gap-1 px-4 py-1 text-brand-600';
      }

      if (view === 'orders') renderOrders();
      if (view === 'admin') renderAdminStores();
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    // ================= ÁREA DO CLIENTE: LOJAS E CARDÁPIO =================
    function setCategoryFilter(cat) {
      currentCategory = cat;
      document.querySelectorAll('.cat-btn').forEach((btn) => {
        if (btn.dataset.cat === cat) {
          btn.className = 'cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-brand-500 text-white shadow-sm';
        } else {
          btn.className = 'cat-btn px-5 py-2.5 rounded-2xl text-sm font-semibold whitespace-nowrap transition bg-white text-slate-700 border border-slate-200 hover:border-brand-300';
        }
      });
      renderStores();
    }

    function renderStores() {
      const query = document.getElementById('search-input').value.trim().toLowerCase();
      const grid = document.getElementById('stores-grid');
      const empty = document.getElementById('stores-empty');

      const filtered = stores.filter((s) => {
        const matchCat = currentCategory === 'Todos' || s.category === currentCategory;
        const matchSearch =
          !query ||
          s.name.toLowerCase().includes(query) ||
          s.category.toLowerCase().includes(query) ||
          (s.menu || []).some((m) => m.name.toLowerCase().includes(query) || (m.description || '').toLowerCase().includes(query));
        return matchCat && matchSearch;
      });

      document.getElementById('stores-count').textContent = `${filtered.length} ${filtered.length === 1 ? 'loja' : 'lojas'}`;

      if (filtered.length === 0) {
        grid.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      grid.innerHTML = filtered
        .map(
          (store) => `
          <div onclick="openMenuModal('${store.id}')" class="group cursor-pointer bg-white rounded-3xl border border-slate-200/80 p-5 shadow-sm hover:shadow-md hover:border-brand-200 transition-all flex flex-col justify-between">
            <div class="flex items-start gap-4">
              <div class="w-16 h-16 rounded-2xl bg-gradient-to-br from-brand-50 to-orange-50 border border-brand-100 flex items-center justify-center shrink-0 overflow-hidden group-hover:scale-105 transition-transform">
                ${renderStoreVisual(store.image, 'text-3xl')}
              </div>
              <div class="min-w-0 flex-1">
                <span class="inline-block text-[11px] font-bold text-brand-600 bg-brand-50 px-2.5 py-0.5 rounded-full mb-1">
                  ${store.category}
                </span>
                <h4 class="font-bold text-slate-900 text-base truncate">${store.name}</h4>
                <div class="flex items-center gap-2 text-xs text-slate-500 mt-1">
                  <span>⏱️ ${store.time}</span>
                  <span>•</span>
                  <span class="${Number(store.deliveryFee) === 0 ? 'text-emerald-600 font-semibold' : ''}">
                    ${Number(store.deliveryFee) === 0 ? 'Entrega grátis' : 'Entrega ' + formatBRL(store.deliveryFee)}
                  </span>
                </div>
              </div>
            </div>
            <div class="mt-4 pt-3 border-t border-slate-100 flex items-center justify-between text-xs font-semibold">
              <span class="text-slate-500">${(store.menu || []).length} itens no cardápio</span>
              <span class="text-brand-600 group-hover:translate-x-0.5 transition-transform">Ver cardápio →</span>
            </div>
          </div>
        `
        )
        .join('');
    }

    function openMenuModal(storeId) {
      const store = stores.find((s) => s.id === storeId);
      if (!store) return;

      document.getElementById('menu-store-icon').innerHTML = renderStoreVisual(store.image, 'text-3xl');
      document.getElementById('menu-store-category').textContent = store.category;
      document.getElementById('menu-store-name').textContent = store.name;
      document.getElementById('menu-store-meta').textContent = `${store.time} • Entrega ${Number(store.deliveryFee) === 0 ? 'Grátis' : formatBRL(store.deliveryFee)}`;

      const list = document.getElementById('menu-products-list');
      if (!store.menu || store.menu.length === 0) {
        list.innerHTML = `<div class="text-center py-12 text-slate-500 text-sm">Este estabelecimento ainda não cadastrou itens no cardápio.</div>`;
      } else {
        list.innerHTML = store.menu
          .map(
            (item) => `
            <div class="bg-white p-4 rounded-2xl border border-slate-200/80 flex items-center justify-between gap-4 shadow-sm">
              <div class="min-w-0">
                <h5 class="font-bold text-slate-900 text-sm sm:text-base">${item.name}</h5>
                <p class="text-xs text-slate-500 mt-0.5 line-clamp-2">${item.description || 'Delicioso item preparado na hora.'}</p>
                <p class="font-extrabold text-brand-600 text-sm mt-2">${formatBRL(item.price)}</p>
              </div>
              <button
                onclick="addToCart('${store.id}', '${item.id}')"
                class="shrink-0 bg-brand-50 hover:bg-brand-500 text-brand-600 hover:text-white font-bold text-xs sm:text-sm px-4 py-2.5 rounded-xl transition active:scale-95"
              >
                + Adicionar
              </button>
            </div>
          `
          )
          .join('');
      }

      const modal = document.getElementById('menu-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeMenuModal() {
      const modal = document.getElementById('menu-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    // ================= CARRINHO E CHECKOUT =================
    function addToCart(storeId, productId) {
      const store = stores.find((s) => s.id === storeId);
      const product = store?.menu.find((p) => p.id === productId);
      if (!store || !product) return;

      // Se já houver itens de outra loja, limpa para manter taxa de entrega correta
      if (cart.length > 0 && cart[0].storeId !== store.id) {
        cart = [];
        showToast(`Carrinho atualizado para ${store.name}.`, 'info');
      }

      const existing = cart.find((c) => c.productId === product.id);
      if (existing) {
        existing.qty += 1;
      } else {
        cart.push({
          storeId: store.id,
          storeName: store.name,
          deliveryFee: Number(store.deliveryFee || 0),
          productId: product.id,
          name: product.name,
          price: Number(product.price),
          qty: 1,
        });
      }

      updateCartUI();
      showToast(`${product.name} adicionado ao carrinho!`);
    }

    function changeCartQty(productId, delta) {
      const idx = cart.findIndex((c) => c.productId === productId);
      if (idx === -1) return;
      cart[idx].qty += delta;
      if (cart[idx].qty <= 0) {
        cart.splice(idx, 1);
      }
      updateCartUI();
    }

    function updateCartUI() {
      const totalItems = cart.reduce((sum, i) => sum + i.qty, 0);
      const subtotal = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const deliveryFee = cart.length > 0 ? cart[0].deliveryFee : 0;
      const total = subtotal + deliveryFee;

      document.getElementById('cart-badge').textContent = totalItems;
      document.getElementById('cart-total-header').textContent = formatBRL(total);

      const list = document.getElementById('cart-items-list');
      const empty = document.getElementById('cart-empty-state');
      const form = document.getElementById('checkout-form');
      const storeLabel = document.getElementById('cart-store-label');

      if (cart.length === 0) {
        list.innerHTML = '';
        empty.classList.remove('hidden');
        form.classList.add('hidden');
        storeLabel.textContent = 'Nenhum item adicionado';
        return;
      }

      storeLabel.textContent = `Pedido em ${cart[0].storeName}`;
      empty.classList.add('hidden');
      form.classList.remove('hidden');

      list.innerHTML = cart
        .map(
          (item) => `
          <div class="flex items-center justify-between gap-3 bg-slate-50 p-3 rounded-2xl border border-slate-200/70">
            <div class="min-w-0 flex-1">
              <p class="font-semibold text-sm text-slate-900 truncate">${item.name}</p>
              <p class="text-xs font-bold text-brand-600 mt-0.5">${formatBRL(item.price * item.qty)}</p>
            </div>
            <div class="flex items-center gap-2 bg-white rounded-xl border border-slate-200 p-1">
              <button onclick="changeCartQty('${item.productId}', -1)" class="w-7 h-7 rounded-lg hover:bg-slate-100 font-bold text-slate-700">-</button>
              <span class="text-sm font-bold w-5 text-center">${item.qty}</span>
              <button onclick="changeCartQty('${item.productId}', 1)" class="w-7 h-7 rounded-lg hover:bg-slate-100 font-bold text-brand-600">+</button>
            </div>
          </div>
        `
        )
        .join('');

      document.getElementById('cart-subtotal').textContent = formatBRL(subtotal);
      document.getElementById('cart-delivery-fee').textContent = deliveryFee === 0 ? 'Grátis' : formatBRL(deliveryFee);
      document.getElementById('cart-total').textContent = formatBRL(total);
    }

    function openCart() {
      const modal = document.getElementById('cart-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeCart() {
      const modal = document.getElementById('cart-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function handleCheckout(e) {
      e.preventDefault();
      if (cart.length === 0) return;

      const address = document.getElementById('checkout-address').value.trim();
      const payment = document.querySelector('input[name="payment"]:checked').value;
      const subtotal = cart.reduce((sum, i) => sum + i.price * i.qty, 0);
      const deliveryFee = cart[0].deliveryFee;
      const total = subtotal + deliveryFee;

      const newOrder = {
        id: 'PED-' + Math.floor(10000 + Math.random() * 90000),
        userEmail: currentUser.email,
        storeName: cart[0].storeName,
        items: [...cart],
        address,
        payment,
        subtotal,
        deliveryFee,
        total,
        status: 'Em preparo',
        createdAt: new Date().toLocaleString('pt-BR'),
      };

      orders.unshift(newOrder);
      localStorage.setItem(STORAGE_KEYS.ORDERS, JSON.stringify(orders));

      cart = [];
      document.getElementById('checkout-form').reset();
      updateCartUI();
      closeCart();
      closeMenuModal();
      showToast(`Pedido ${newOrder.id} confirmado com sucesso!`);
      navigateTo('orders');
    }

    // ================= MEUS PEDIDOS =================
    function renderOrders() {
      const userOrders = currentUser.role === 'admin'
        ? orders
        : orders.filter((o) => o.userEmail === currentUser.email);

      const list = document.getElementById('orders-list');
      const empty = document.getElementById('orders-empty');

      if (userOrders.length === 0) {
        list.innerHTML = '';
        empty.classList.remove('hidden');
        return;
      }

      empty.classList.add('hidden');
      list.innerHTML = userOrders
        .map(
          (order) => `
          <div class="bg-white rounded-3xl border border-slate-200 p-5 shadow-sm space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2 pb-3 border-b border-slate-100">
              <div>
                <span class="text-xs font-bold text-slate-400">${order.id} • ${order.createdAt}</span>
                <h4 class="font-extrabold text-slate-900 text-base">${order.storeName}</h4>
              </div>
              <span class="inline-flex items-center gap-1.5 px-3 py-1 rounded-full text-xs font-bold bg-emerald-50 text-emerald-700 border border-emerald-200">
                <span class="w-2 h-2 rounded-full bg-emerald-500 animate-pulse"></span>
                ${order.status}
              </span>
            </div>
            <ul class="text-sm text-slate-700 space-y-1">
              ${order.items.map((i) => `<li class="flex justify-between"><span>${i.qty}x ${i.name}</span><span class="font-medium">${formatBRL(i.price * i.qty)}</span></li>`).join('')}
            </ul>
            <div class="pt-3 border-t border-slate-100 flex flex-wrap items-center justify-between gap-2 text-xs text-slate-500">
              <span>📍 ${order.address} • Pagamento: <strong>${order.payment}</strong></span>
              <span class="text-base font-extrabold text-slate-900">Total: ${formatBRL(order.total)}</span>
            </div>
          </div>
        `
        )
        .join('');
    }

    // ================= PAINEL DO ADMINISTRADOR =================
    function renderAdminStores() {
      const list = document.getElementById('admin-stores-list');
      if (stores.length === 0) {
        list.innerHTML = `<div class="lg:col-span-2 text-center py-12 bg-white rounded-3xl border border-dashed border-slate-300 text-slate-500">Nenhum estabelecimento cadastrado ainda. Clique em "Novo Estabelecimento".</div>`;
        return;
      }

      list.innerHTML = stores
        .map(
          (store) => `
          <div class="bg-white rounded-3xl border border-slate-200 p-5 shadow-sm flex flex-col justify-between gap-4">
            <div class="flex items-start gap-4">
              <div class="w-14 h-14 rounded-2xl bg-slate-100 flex items-center justify-center shrink-0 overflow-hidden">
                ${renderStoreVisual(store.image, 'text-3xl')}
              </div>
              <div class="flex-1 min-w-0">
                <span class="text-[11px] font-bold text-brand-600 bg-brand-50 px-2.5 py-0.5 rounded-full">${store.category}</span>
                <h4 class="font-bold text-slate-900 text-base truncate mt-1">${store.name}</h4>
                <p class="text-xs text-slate-500">${store.time} • Entrega: ${formatBRL(store.deliveryFee)} • ${(store.menu || []).length} produtos</p>
              </div>
            </div>
            <div class="flex items-center justify-end gap-2 pt-3 border-t border-slate-100">
              <button
                onclick="openStoreFormModal('${store.id}')"
                class="px-4 py-2 rounded-xl text-xs font-bold bg-slate-100 hover:bg-slate-200 text-slate-700 transition"
              >
                ✏️ Editar / Cardápio
              </button>
              <button
                onclick="deleteStore('${store.id}')"
                class="px-4 py-2 rounded-xl text-xs font-bold bg-red-50 hover:bg-red-100 text-red-600 transition"
              >
                🗑️ Excluir
              </button>
            </div>
          </div>
        `
        )
        .join('');
    }

    function openStoreFormModal(storeId = null) {
      if (!currentUser || currentUser.role !== 'admin') return;

      const form = document.getElementById('admin-store-form');
      form.reset();
      document.getElementById('edit-store-id').value = storeId || '';

      if (storeId) {
        const store = stores.find((s) => s.id === storeId);
        if (!store) return;
        document.getElementById('admin-modal-title').textContent = 'Editar Estabelecimento';
        document.getElementById('store-name').value = store.name;
        document.getElementById('store-category').value = store.category;
        document.getElementById('store-image').value = store.image;
        document.getElementById('store-time').value = store.time;
        document.getElementById('store-fee').value = store.deliveryFee;
        tempProducts = JSON.parse(JSON.stringify(store.menu || []));
      } else {
        document.getElementById('admin-modal-title').textContent = 'Novo Estabelecimento';
        tempProducts = [];
      }

      renderTempProducts();
      const modal = document.getElementById('admin-store-modal');
      modal.classList.remove('hidden');
      modal.classList.add('flex');
    }

    function closeStoreFormModal() {
      const modal = document.getElementById('admin-store-modal');
      modal.classList.add('hidden');
      modal.classList.remove('flex');
    }

    function addTempProduct() {
      const name = document.getElementById('temp-prod-name').value.trim();
      const price = parseFloat(document.getElementById('temp-prod-price').value);
      const description = document.getElementById('temp-prod-desc').value.trim();

      if (!name || isNaN(price) || price < 0) {
        showToast('Informe o nome e um preço válido para o item.', 'error');
        return;
      }

      tempProducts.push({
        id: 'prod-' + Date.now() + '-' + Math.floor(Math.random() * 1000),
        name,
        price,
        description,
      });

      document.getElementById('temp-prod-name').value = '';
      document.getElementById('temp-prod-price').value = '';
      document.getElementById('temp-prod-desc').value = '';
      renderTempProducts();
    }

    function removeTempProduct(id) {
      tempProducts = tempProducts.filter((p) => p.id !== id);
      renderTempProducts();
    }

    function renderTempProducts() {
      const list = document.getElementById('temp-products-list');
      if (tempProducts.length === 0) {
        list.innerHTML = `<p class="text-xs text-slate-400 text-center py-3">Nenhum item adicionado ao cardápio ainda.</p>`;
        return;
      }
      list.innerHTML = tempProducts
        .map(
          (p) => `
          <div class="flex items-center justify-between gap-2 bg-white border border-slate-200 px-3.5 py-2.5 rounded-xl text-sm">
            <div class="min-w-0">
              <p class="font-semibold text-slate-800 truncate">${p.name} <span class="text-brand-600 font-bold ml-1">${formatBRL(p.price)}</span></p>
              ${p.description ? `<p class="text-xs text-slate-500 truncate">${p.description}</p>` : ''}
            </div>
            <button type="button" onclick="removeTempProduct('${p.id}')" class="text-red-500 hover:bg-red-50 px-2 py-1 rounded-lg text-xs font-bold shrink-0">
              Remover
            </button>
          </div>
        `
        )
        .join('');
    }

    function saveStore(e) {
      e.preventDefault();
      if (!currentUser || currentUser.role !== 'admin') return;

      const editId = document.getElementById('edit-store-id').value;
      const category = document.getElementById('store-category').value;
      const defaultEmoji = category === 'Lanchonete' ? '🍔' : category === 'Pizzaria' ? '🍕' : '🍛';

      const storeData = {
        id: editId || 'store-' + Date.now(),
        name: document.getElementById('store-name').value.trim(),
        category,
        image: document.getElementById('store-image').value.trim() || defaultEmoji,
        time: document.getElementById('store-time').value.trim(),
        deliveryFee: parseFloat(document.getElementById('store-fee').value) || 0,
        menu: [...tempProducts],
      };

      if (editId) {
        const idx = stores.findIndex((s) => s.id === editId);
        if (idx !== -1) stores[idx] = storeData;
        showToast('Estabelecimento atualizado!');
      } else {
        stores.unshift(storeData);
        showToast('Estabelecimento adicionado com sucesso!');
      }

      localStorage.setItem(STORAGE_KEYS.STORES, JSON.stringify(stores));
      closeStoreFormModal();
      renderAdminStores();
      renderStores();
    }

    function deleteStore(storeId) {
      if (!currentUser || currentUser.role !== 'admin') return;
      stores = stores.filter((s) => s.id !== storeId);
      localStorage.setItem(STORAGE_KEYS.STORES, JSON.stringify(stores));
      showToast('Estabelecimento removido.', 'info');
      renderAdminStores();
      renderStores();
    }

    // ================= INÍCIO =================
    window.addEventListener('DOMContentLoaded', () => {
      loadData();
      initAppView();
    });
  </script>
</body>
</html>
```
