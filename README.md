# Vue Router 4. Vue Router для каждого
### Узнайте, как создавать мощные одностраничные приложения во Vue с помощью Vue Router.

---

## Введение

Vue Router — это официальная библиотека маршрутизации для Vue.js. Она позволяет создавать одностраничные приложения (SPA), в которых переходы между «страницами» происходят без перезагрузки всего документа. Вся логика отображения компонентов управляется на клиенте, а URL в адресной строке браузера обновляется синхронно.

С выходом Vue 3 Vue Router получил четвёртую мажорную версию. В ней полностью переработаны внутренние механизмы, появилась поддержка Composition API, улучшена работа с TypeScript и динамическими импортами, а также изменены некоторые подходы (например, обработка 404 и history-режимы). В этом руководстве мы детально разберём все ключевые возможности Vue Router 4 — от установки до продвинутых сценариев.

---

## Установка и базовая настройка

### Установка

Если вы создаёте проект через Vite или Vue CLI, выберите роутер при инициализации. Для ручной установки выполните:

```
npm install vue-router@4
# или
yarn add vue-router@4

Создание экземпляра роутера
Типичная структура — отдельный файл router/index.js:


// router/index.js
import { createRouter, createWebHistory } from 'vue-router'
import Home from '../views/Home.vue'
import About from '../views/About.vue'

const routes = [
  { path: '/', component: Home },
  { path: '/about', component: About },
]

const router = createRouter({
  history: createWebHistory(),
  routes, // сокращение от routes: routes
})

export default router
Подключение к приложению
В main.js подключаем роутер через app.use():


// main.js
import { createApp } from 'vue'
import App from './App.vue'
import router from './router'

const app = createApp(App)
app.use(router)
app.mount('#app')
Теперь в корневом компоненте App.vue нужно разместить <router-view> — именно сюда будут рендериться компоненты, соответствующие текущему маршруту:


<template>
  <div id="app">
    <nav>
      <router-link to="/">Home</router-link> |
      <router-link to="/about">About</router-link>
    </nav>
    <router-view />
  </div>
</template>
Основы маршрутизации
<router-link>
Компонент <router-link> создаёт обычную ссылку, но вместо полной перезагрузки страницы Vue Router перехватывает клик и обновляет URL, после чего подставляет нужный компонент в <router-view>.


<!-- простая строковая запись -->
<router-link to="/about">О нас</router-link>

<!-- объектная запись (именованный маршрут) -->
<router-link :to="{ name: 'about' }">О нас</router-link>
Активные классы
По умолчанию для текущей активной ссылки добавляются классы router-link-active и router-link-exact-active (для точного совпадения). Их можно стилизовать или переопределить через параметры linkActiveClass и linkExactActiveClass при создании роутера.


const router = createRouter({
  history: createWebHistory(),
  routes,
  linkActiveClass: 'my-active',
  linkExactActiveClass: 'my-exact-active',
})
<router-view>
Это компонент-контейнер, в который рендерится компонент, соответствующий текущему маршруту. Если маршрут имеет вложенные дочерние пути, внутри компонента также должен быть свой <router-view>.

Определение маршрутов
Каждый маршрут — это объект как минимум с полями path и component. Поле component принимает сам компонент (не строку, не промис в базовом варианте, хотя ленивые загрузки — это функция, возвращающая Promise).


const routes = [
  { path: '/', component: Home },
  { path: '/contact', component: Contact },
]
Приоритет маршрутов
Роутер проходит по массиву маршрутов сверху вниз и использует первый совпавший. Поэтому более специфичные маршруты должны идти раньше общих, а универсальный 404-маршрут — самым последним.

Динамические маршруты
Часто нужно отображать один и тот же компонент для разных сущностей, например страницу пользователя по его ID.


{ path: '/user/:id', component: User }
Теперь :id — динамический сегмент. Внутри компонента мы можем получить его значение.

Доступ к параметрам
Options API:
this.$route.params.id

Composition API (script setup):


<script setup>
import { useRoute } from 'vue-router'
const route = useRoute()
console.log(route.params.id)
</script>
Реакция на изменение параметров
Если вы переходите с /user/1 на /user/2, экземпляр компонента может быть переиспользован (если маршрут тот же). Чтобы отследить изменение, используйте:

Options API: хук beforeRouteUpdate

Composition API: watch или onBeforeRouteUpdate


<script setup>
import { watch } from 'vue'
import { useRoute } from 'vue-router'

const route = useRoute()
watch(() => route.params.id, (newId) => {
  // загрузка данных для нового пользователя
})
</script>
Также можно использовать:


<script setup>
import { onBeforeRouteUpdate } from 'vue-router'
onBeforeRouteUpdate((to, from) => {
  // to.params.id
})
</script>
Несколько динамических сегментов

{ path: '/post/:category/:slug', component: Post }
Опциональные параметры (с ?)
В Vue Router 4 можно пометить параметр как необязательный:


{ path: '/search/:keyword?' }
Теперь /search и /search/vue будут соответствовать этому маршруту.

Вложенные маршруты (Nested Routes)
Реальные интерфейсы обычно имеют вложенную структуру, например, пользовательский раздел с сайдбаром, внутри которого несколько подстраниц.


{
  path: '/user/:id',
  component: User,
  children: [
    { path: '', component: UserProfile },       // /user/:id
    { path: 'posts', component: UserPosts },    // /user/:id/posts
    { path: 'settings', component: UserSettings }
  ]
}
В компоненте User.vue нужно разместить собственный <router-view>, куда будут вставляться дочерние компоненты:


<template>
  <div class="user">
    <h2>Пользователь {{ $route.params.id }}</h2>
    <nav>
      <router-link to="profile">Профиль</router-link>
      <router-link to="posts">Посты</router-link>
    </nav>
    <router-view />
  </div>
</template>
Обратите внимание: вложенные ссылки могут использовать относительные пути (без /), что очень удобно — они разрешатся относительно текущего маршрута.

Программная навигация
Vue Router предоставляет API для навигации из JavaScript-кода.

router.push
Аналог <router-link :to="...">. Добавляет запись в историю браузера.


import { useRouter } from 'vue-router'
const router = useRouter()

// строка пути
router.push('/about')

// объект с именем маршрута
router.push({ name: 'user', params: { id: 123 } })

// путь с query-параметрами
router.push({ path: '/search', query: { q: 'vue' } })
Важно: если указываете path, params игнорируются. Используйте либо name + params, либо полный path.

router.replace
Действует как push, но не сохраняет текущую запись в истории. Полезно при редиректах после логина.


router.replace('/dashboard')
router.go
Аналог window.history.go. Позволяет перемещаться по истории вперёд/назад.


router.go(-1)  // назад
router.go(1)   // вперёд
Обработка результата навигации
push и replace возвращают Promise, который разрешается после завершения навигации или отклоняется, если она была отменена (например, навигационным хуком). Можно обработать успех/неудачу:


router.push('/some-path')
  .then(() => { /* навигация успешна */ })
  .catch(err => { /* обработать ошибку, например NavigationFailure */ })
Именованные маршруты
Присвоение маршруту имени делает навигацию более гибкой и защищает от опечаток в путях.


const routes = [
  {
    path: '/user/:id',
    name: 'user',
    component: User,
  }
]
Теперь вместо длинного пути можно использовать:


<router-link :to="{ name: 'user', params: { id: 123 } }">Пользователь</router-link>
Именованные маршруты особенно удобны, когда у вас глубоко вложенные пути или параметры изменяются в нескольких местах.

Именованные представления (Named Views)
Иногда на одном маршруте нужно отобразить несколько компонентов одновременно, например, сайдбар и основной контент. Для этого используются именованные <router-view> и соответствующие ключи в описании маршрута.


<template>
  <router-view />           <!-- default -->
  <router-view name="sidebar" />
</template>
Маршрут:


{
  path: '/dashboard',
  components: {
    default: DashboardMain,
    sidebar: DashboardSidebar,
  }
}
Если нужен только default, используется короткая форма с component. А для нескольких представлений — components (объект). Именованные представления позволяют создавать сложные макеты без дублирования логики.

Перенаправления и псевдонимы
Redirect
Перенаправление указывает, что при переходе на один URL пользователь будет переадресован на другой.


{ path: '/home', redirect: '/' }
// или с функцией:
{ path: '/user/:id', redirect: to => { return { path: '/profile/' + to.params.id } } }
Также можно указать именованный маршрут:


{ path: '/old', redirect: { name: 'new-route' } }
Alias
Псевдоним позволяет оставаться на том же маршруте, но доступном по другому URL. Компонент не перерендеривается, URL меняется.


{ path: '/about', component: About, alias: '/info' }
Теперь /about и /info покажут один и тот же компонент About.

Передача пропсов в компоненты маршрута (Props)
Использование $route.params тесно связывает компонент с роутером, что усложняет тестирование и переиспользование. Вместо этого можно передавать параметры как обычные props.

Булево значение
javascript
{ path: '/user/:id', component: User, props: true }
Теперь User получит id как prop:


<script setup>
defineProps(['id'])
</script>
<template>
  <div>User {{ id }}</div>
</template>
Объектный режим
Для статических props:


{ path: '/static', component: StaticPage, props: { message: 'Привет' } }
Функциональный режим
Позволяет манипулировать параметрами перед передачей:


{
  path: '/search/:keyword?',
  component: SearchResults,
  props: route => ({ query: route.params.keyword || '' })
}
Таким образом компонент получает чистый query, оставаясь независимым от роутера.

Режимы истории (History Mode)
Vue Router 4 предоставляет две основные стратегии управления URL:

HTML5 History Mode (createWebHistory)
Использует History API (pushState, replaceState). URL выглядят естественно: https://example.com/user/123. Требует настройки на сервере, чтобы при прямом переходе по адресу сервер отдавал тот же index.html (иначе — 404).


import { createRouter, createWebHistory } from 'vue-router'
const router = createRouter({
  history: createWebHistory(),
  routes,
})
Пример конфигурации для Nginx:

nginx
location / {
  try_files $uri $uri/ /index.html;
}
Hash Mode (createWebHashHistory)
Использует хэш-часть URL, которая не отправляется на сервер: https://example.com/#/user/123. Не требует дополнительной настройки сервера.


import { createRouter, createWebHashHistory } from 'vue-router'
const router = createRouter({
  history: createWebHashHistory(),
  routes,
})
Выбор режима зависит от требований SEO и возможностей хостинга.

Навигационные хуки (Navigation Guards)
Хуки позволяют контролировать навигацию: проверять авторизацию, подгружать данные, предотвращать случайные переходы.

Глобальные хуки
Регистрируются на экземпляре router.

beforeEach(to, from, next) или с возвратом значения
В Vue Router 4 рекомендуется использовать return вместо вызова next() (хотя next всё ещё поддерживается).


router.beforeEach((to, from) => {
  const isAuthenticated = store.state.auth.isLoggedIn
  if (to.meta.requiresAuth && !isAuthenticated) {
    return { name: 'login', query: { redirect: to.fullPath } }
  }
  // если вернули undefined или true — навигация разрешена
})
Можно возвращать:

false — отмена текущей навигации.

строку или объект маршрута — перенаправление.

beforeResolve
Вызывается после того, как все beforeRouteEnter и компоненты загружены, но перед подтверждением навигации. Подходит для логики, которая должна выполниться после разрешения асинхронных компонентов.


router.beforeResolve(async (to) => {
  if (to.meta.requireData) {
    await loadSomeGlobalData()
  }
})
afterEach(to, from, failure?)
Вызывается после завершения навигации. Не влияет на сам переход (нельзя отменить). Полезен для аналитики, обновления заголовков.


router.afterEach((to, from) => {
  document.title = to.meta.title || 'Мой сайт'
})
Хуки для конкретного маршрута (beforeEnter)
Задаются в объекте маршрута. Срабатывают только при входе на данный маршрут.


const routes = [
  {
    path: '/admin',
    component: Admin,
    beforeEnter: (to, from) => {
      // проверка прав
    }
  }
]
Можно передавать массив функций — они вызовутся последовательно.

Хуки в компоненте
Options API:


<script>
export default {
  beforeRouteEnter(to, from, next) {
    // нет доступа к `this`, компонент ещё не создан
    next(vm => { /* vm – экземпляр компонента */ })
  },
  beforeRouteUpdate(to, from) {
    // компонент переиспользуется, можно использовать this
  },
  beforeRouteLeave(to, from) {
    // например, спросить подтверждение
    const answer = window.confirm('Уйти?')
    if (!answer) return false
  }
}
</script>
Composition API:

В setup доступны два хука:


<script setup>
import { onBeforeRouteUpdate, onBeforeRouteLeave } from 'vue-router'

onBeforeRouteUpdate((to, from) => {
  // аналогично beforeRouteUpdate
})
onBeforeRouteLeave((to, from) => {
  // аналогично beforeRouteLeave
})
</script>
Для beforeRouteEnter в Composition API прямого аналога нет, но можно вынести логику в глобальный хук или в beforeEnter маршрута.

Порядок срабатывания
beforeEach (глобальный)

beforeEnter (в конфиге маршрута)

beforeRouteEnter (в компоненте)

beforeResolve (глобальный)

afterEach (глобальный)

Срабатывание beforeRouteUpdate при переходах между одинаковыми компонентами.

Метаданные маршрутов (Route Meta)
К каждому маршруту можно добавить объект meta для хранения произвольной информации: заголовок страницы, флаг авторизации, роли.


const routes = [
  {
    path: '/dashboard',
    component: Dashboard,
    meta: { requiresAuth: true, title: 'Панель управления' }
  }
]
Доступ к метаданным:

$route.meta в шаблоне или Options API

useRoute().meta в Composition API


router.beforeEach((to) => {
  document.title = to.meta.title || 'Приложение'
})
Мета-поля также наследуются от родительского маршрута, если у дочернего нет собственного значения. Для того чтобы получить объединённые метаданные, Vue Router 4 предоставляет to.matched, который содержит все совпавшие сегменты от корневого до конечного.

Анимации переходов (Transitions)
Vue Router прекрасно сочетается со встроенным компонентом <Transition>, оборачивая <router-view>.


<template>
  <router-view v-slot="{ Component }">
    <transition name="fade" mode="out-in">
      <component :is="Component" />
    </transition>
  </router-view>
</template>

<style>
.fade-enter-active, .fade-leave-active {
  transition: opacity 0.3s;
}
.fade-enter-from, .fade-leave-to {
  opacity: 0;
}
</style>
Атрибут mode="out-in" обеспечивает плавную последовательность: сначала уходит старый компонент, потом входит новый.

Анимации на основе маршрута
Можно задавать разные анимации в зависимости от маршрута с помощью метаданных:


{ path: '/page1', component: Page1, meta: { transition: 'slide-left' } }
vue
<router-view v-slot="{ Component, route }">
  <transition :name="route.meta.transition || 'fade'">
    <component :is="Component" />
  </transition>
</router-view>
Поведение прокрутки (Scroll Behavior)
При навигации важно управлять положением скролла. Vue Router позволяет задать функцию scrollBehavior при создании роутера.


const router = createRouter({
  history: createWebHistory(),
  routes,
  scrollBehavior(to, from, savedPosition) {
    // если пользователь возвращается назад, восстанавливаем сохранённую позицию
    if (savedPosition) {
      return savedPosition
    }
    // если есть якорь (hash)
    if (to.hash) {
      return { el: to.hash, behavior: 'smooth' }
    }
    // всегда скролл наверх
    return { top: 0 }
  }
})
savedPosition доступен только при навигации через кнопки браузера или router.go() (popstate).

Для асинхронных действий (например, подождать рендер) можно вернуть Promise, разрешающийся объектом позиции.

Ленивая загрузка маршрутов (Lazy Loading)
Разделение кода — один из ключевых инструментов производительности. Vue Router поддерживает динамический импорт компонентов.


const User = () => import('../views/User.vue')
const Admin = () => import('../views/Admin.vue')

const routes = [
  { path: '/user/:id', component: User },
  { path: '/admin', component: Admin }
]
Теперь сборщик (Vite/Webpack) выделит каждый такой компонент в отдельный чанк, который загрузится только при переходе на маршрут.

Магические комментарии для группировки
С помощью Webpack-специфичных комментариев можно объединить несколько маршрутов в один чанк.


const UserProfile = () => import(/* webpackChunkName: "user" */ '../views/UserProfile.vue')
const UserPosts = () => import(/* webpackChunkName: "user" */ '../views/UserPosts.vue')
Vite поддерживает аналогичный механизм, но с использованием /* chunkName: ... */ (зависит от версии и плагинов). Также можно управлять через конфигурацию сборщика.

Обработка ошибок 404 (Not Found)
В Vue Router 4 синтаксис catch-all маршрута изменился по сравнению с 3-й версией. Теперь нужно использовать параметр с регулярным выражением:


{ path: '/:pathMatch(.*)*', name: 'not-found', component: NotFound }
pathMatch будет содержать несовпавший путь. В компоненте вы можете показать, что именно не найдено:


<template>
  <div>Страница {{ $route.params.pathMatch }} не существует</div>
</template>
Порядок имеет значение: этот маршрут обязательно должен идти последним в массиве routes.

Vue Router и Composition API
Composition API открывает новые удобные способы работы с роутером.

useRouter и useRoute
Внутри setup() или <script setup> импортируем:

<script setup>
import { useRouter, useRoute } from 'vue-router'

const router = useRouter()
const route = useRoute()

// текущий путь
console.log(route.path)
// программный переход
router.push('/about')
</script>
Эти функции возвращают реактивные объекты, поэтому их можно использовать в computed, watch и т.д.

Замена хуков Options API
Как упоминалось ранее, вместо beforeRouteUpdate и beforeRouteLeave можно использовать onBeforeRouteUpdate и onBeforeRouteLeave:

<script setup>
import { onBeforeRouteLeave } from 'vue-router'
onBeforeRouteLeave((to, from) => {
  const answer = window.confirm('У вас есть несохранённые данные. Уйти?')
  if (!answer) return false
})
</script>
Для beforeRouteEnter решения нет, потому что на этапе, где нет экземпляра, композиционный хук бесполезен. Рекомендуется переносить такую логику в beforeEnter маршрута или глобальные хуки.

Инъекция роутера в Composition API без useRouter
useRouter и useRoute — это по сути обёртки над inject. Они должны вызываться внутри синхронного setup-контекста. Не получится использовать их в обычных функциях-хелперах без проброса роутера.

Типизация с TypeScript
Vue Router 4 имеет улучшенную поддержку TypeScript. Базовую типизацию можно применять уже на этапе объявления маршрутов.

Типизация конфигурации

import type { RouteRecordRaw } from 'vue-router'

const routes: RouteRecordRaw[] = [
  {
    path: '/user/:id',
    name: 'user',
    component: () => import('../views/User.vue'),
    props: true,
    meta: { requiresAuth: true }
  }
]
Типизированные params
Чтобы получать правильные типы для route.params, можно использовать модули с объявлениями (vue-router.d.ts) или специальные инструменты (например, unplugin-vue-router). В ручном режиме можно кастовать:

import { useRoute } from 'vue-router'

interface UserRouteParams {
  id: string
}

const route = useRoute()
const userId = (route.params as unknown as UserRouteParams).id
Типизация навигационных хуков
Глобальные хуки тоже получают тип RouteLocationNormalized для to и from. При необходимости можно сужать типы через дженерики, но в большинстве случаев это избыточно.

Расширенные темы
Query-параметры
$route.query (или route.query) содержит объект с параметрами строки запроса. В отличие от params, query не участвуют в сопоставлении маршрута, но доступны в навигации.

router.push({ name: 'search', query: { q: 'vue', page: '2' } })
// URL: /search?q=vue&page=2
Значения query всегда строки (или массивы строк), даже если вы передаёте число.

Активные классы и их кастомизация
Выше упоминались linkActiveClass и linkExactActiveClass. Кроме глобальной настройки, можно задать классы индивидуально для каждой ссылки через пропс active-class и exact-active-class.

vue
<router-link to="/" active-class="highlight" exact-active-class="exact-highlight">
  Главная
</router-link>
Обработка ошибок навигации
Если навигация отменена хуком, router.push возвращает rejected Promise с объектом NavigationFailure. Vue Router экспортирует утилиту isNavigationFailure для проверки типа ошибки.

import { isNavigationFailure, NavigationFailureType } from 'vue-router'

router.push('/admin').catch(failure => {
  if (isNavigationFailure(failure, NavigationFailureType.redirected)) {
    // это было перенаправление, всё в порядке
    return
  }
  console.warn(failure)
})
Типы ошибок: aborted, cancelled, duplicated.

Сохранение состояния с <KeepAlive>
Чтобы кэшировать компоненты маршрута и не терять их состояние (прокрутка, данные формы), оберните <router-view> в <KeepAlive>.

vue
<template>
  <router-view v-slot="{ Component }">
    <keep-alive>
      <component :is="Component" />
    </keep-alive>
  </router-view>
</template>
Можно управлять кэшированием через include/exclude по именам компонентов.

Хэш-якоря внутри страницы
Иногда нужно прокрутиться к элементу внутри компонента. Используйте hash в URL: /page#section. В scrollBehavior можно отловить to.hash и вернуть соответствующий { el: to.hash }.

Динамическое добавление маршрутов
В больших приложениях маршруты могут добавляться после инициализации (например, на основе прав).

router.addRoute({ path: '/new-route', component: NewRoute })
Можно добавить дочерний маршрут к существующему, передав первым аргументом имя родителя:

router.addRoute('user', { path: 'comments', component: UserComments })
Для удаления используйте router.removeRoute(name).

Миграция с Vue Router 3.x (краткий обзор)
Если вы переходите с Vue Router 3, учтите ключевые отличия:

Инициализация: new VueRouter(...) → createRouter(...).

История: mode: 'history' → history: createWebHistory(); mode: 'hash' → history: createWebHashHistory().

Catch-all 404: path: '*' → path: '/:pathMatch(.*)*'.

Навигационные хуки: рекомендуется возвращать значение вместо вызова next(), хотя next поддерживается для обратной совместимости.

base опция: перенесена в первый аргумент createWebHistory('/base/').

* в динамических сегментах: чтобы повторить поведение path: '/user-*' из 3-й версии, используйте регулярку: path: '/user-:afterUser(.*)'.
