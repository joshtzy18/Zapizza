<script setup>
import { switchTheme } from "../theme";
</script>

<template>
    <header class="bg-slate-800 text-white">
        <nav
            class="p-6 mx-auto max-w-screen-lg flex items-center justify-between"
        >
            <Link :href="route('home')">Home</Link>
            <div>
                <button
                    @click="switchTheme"
                    class="hover:bg-slate-700 w-6 h-6 grid place-content-center rounded-full hover:outline outline-1 outline-white"
                >
                    <i class="fa-solid fa-circle-half-stroke"></i>
                </button>
            </div>
        </nav>
    </header>

    <main
        class="p-6 mx-auto max-w-screen-lg bg-slate-100 text-slate-900 dark:bg-slate-700 dark:text-white"
    >
        <slot />
    </main>
</template>
