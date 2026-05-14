# Autenticação com Vuex

## O que é?

Autenticação é o processo de verificar se o usuário pode acessar o sistema.

O :contentReference[oaicite:0]{index=0} é usado para armazenar informações globais da aplicação, como:
- usuário logado
- token
- status de autenticação

---

# Fluxo da autenticação

```txt
Usuário faz login
      ↓
Componente envia os dados
      ↓
Action faz requisição para API
      ↓
API retorna token
      ↓
Mutation salva o token
      ↓
State é atualizado
      ↓
Usuário autenticado
```

---

# Estrutura básica do Vuex

## State

Armazena os dados globais.

```js
state: {
  token: '',
  usuarioLogado: false
}
```

---

## Mutations

Alteram o state.

```js
mutations: {
  LOGIN(state, token) {
    state.token = token
    state.usuarioLogado = true
  }
}
```

---

## Actions

Executam código assíncrono.

```js
actions: {
  login(context, usuario) {
    // chamada para API
  }
}
```

---

## Getters

Retornam informações do state.

```js
getters: {
  estaLogado(state) {
    return state.usuarioLogado
  }
}
```

---

# Exemplo simples

```js
import Vue from 'vue'
import Vuex from 'vuex'

Vue.use(Vuex)

export default new Vuex.Store({

  state: {
    token: '',
    usuarioLogado: false
  },

  mutations: {

    LOGIN(state, token) {
      state.token = token
      state.usuarioLogado = true
    },

    LOGOUT(state) {
      state.token = ''
      state.usuarioLogado = false
    }
  },

  actions: {

    login(context, usuario) {

      if(usuario.email === 'admin@admin.com'
        && usuario.senha === '123') {

        context.commit('LOGIN', 'token-falso')
      }
    },

    logout(context) {
      context.commit('LOGOUT')
    }
  }
})
```

---

# Componente Login

```vue
<template>
  <div>

    <input
      type="email"
      v-model="usuario.email">

    <input
      type="password"
      v-model="usuario.senha">

    <button @click="login">
      Entrar
    </button>

  </div>
</template>

<script>
export default {

  data() {
    return {
      usuario: {
        email: '',
        senha: ''
      }
    }
  },

  methods: {

    login() {
      this.$store.dispatch(
        'login',
        this.usuario
      )
    }
  }
}
</script>
```

---

# LocalStorage

Usado para manter o token salvo mesmo após atualizar a página.

Salvar:

```js
localStorage.setItem('token', token)
```

Recuperar:

```js
localStorage.getItem('token')
```

Remover:

```js
localStorage.removeItem('token')
```

---

# Proteção de rotas

Com :contentReference[oaicite:1]{index=1}:

```js
router.beforeEach((to, from, next) => {

  const autenticado =
    store.state.usuarioLogado

  if(to.meta.requerAuth && !autenticado) {
    next('/login')
  } else {
    next()
  }
})
```

---

# Boas práticas

- usar Actions para chamadas HTTP
- usar Mutations para alterar o state
- nunca alterar o state diretamente
- salvar token no localStorage
- proteger rotas privadas

---
