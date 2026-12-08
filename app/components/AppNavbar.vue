
<script setup>
import {
  House,
  UserRound,
  CodeXml,
  Award,
  Mail,
  Menu,
  X
} from 'lucide-vue-next'

const menuOpen = ref(false)
const route = useRoute()

const links = [
  { name: 'Home', path: '/', icon: House },
  { name: 'About', path: '/about', icon: UserRound },
  { name: 'Tech Stack', path: '/techstack', icon: CodeXml },
  { name: 'Certifications', path: '/certs', icon: Award },
  { name: 'Contact', path: '/contact', icon: Mail }
]

watch(() => route.path, () => {
  menuOpen.value = false
})
</script>

<template>
  <header
    class="sticky top-0 z-50 border-b
           border-base-300 bg-base-100/95 backdrop-blur-xl"
  >
    <nav class="navbar mx-auto max-w-6xl px-6 py-3">

      <div class="flex-1">
        <NuxtLink
          to="/"
          class="text-xl font-bold tracking-wider"
        >
          NICO<span class="text-primary">.</span>
        </NuxtLink>
      </div>

      <!-- Desktop navigation -->
      <ul class="hidden lg:flex items-center gap-2">
        <li v-for="link in links" :key="link.path">
          <NuxtLink
            :to="link.path"
            class="flex items-center gap-2 rounded-lg
                   px-3 py-2 text-sm text-slate-400
                   transition-colors hover:text-primary"
            exact-active-class="!text-primary bg-primary/10"
          >
            <component :is="link.icon" :size="17" />
            {{ link.name }}
          </NuxtLink>
        </li>
      </ul>

      <!-- Mobile menu button -->
      <button
        class="btn btn-ghost btn-square lg:hidden"
        :aria-expanded="menuOpen"
        aria-controls="mobile-navigation"
        aria-label="Toggle navigation"
        @click="menuOpen = !menuOpen"
      >
        <X v-if="menuOpen" :size="24" />
        <Menu v-else :size="24" />
      </button>
    </nav>

    <!-- Mobile navigation -->
    <Transition name="menu">
      <div
        v-if="menuOpen"
        id="mobile-navigation"
        class="lg:hidden border-t border-base-300 p-4"
      >
        <ul class="menu w-full gap-1">
          <li v-for="link in links" :key="link.path">
            <NuxtLink
              :to="link.path"
              exact-active-class="text-primary bg-primary/10"
              @click="menuOpen = false"
            >
              <component :is="link.icon" :size="18" />
              {{ link.name }}
            </NuxtLink>
          </li>
        </ul>
      </div>
    </Transition>
  </header>
</template>

<style scoped>
.menu-enter-active,
.menu-leave-active {
  transition: opacity 0.2s, transform 0.2s;
}

.menu-enter-from,
.menu-leave-to {
  opacity: 0;
  transform: translateY(-10px);
}
</style>
