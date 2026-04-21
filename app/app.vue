<template>
    <div>
        <nav class="fixed top-0 left-0 w-full z-50 bg-white shadow-md">
            <div class="container mx-auto px-4 h-16 flex items-center justify-between">
                <div class="flex-shrink-0">
                    <img src="/emblem_logotype-b.svg" alt="Logo" class="h-10 w-auto object-contain" />
                </div>

                <div class="flex items-center space-x-6">
                    <NuxtLink to="/" class="hover:text-red-500 font-bold">Home</NuxtLink>
                    <NuxtLink to="/about" class="hover:text-red-500 font-bold">About</NuxtLink>
                    <NuxtLink to="/team" class="hover:text-red-500 font-bold">Team</NuxtLink>
                    <NuxtLink to="/rules" class="hover:text-red-500 font-bold">Rules</NuxtLink>
                    <NuxtLink to="/skills" class="hover:text-red-500 font-bold">Skills</NuxtLink>
                    <NuxtLink to="/news" class="hover:text-red-500 font-bold">News</NuxtLink>
                </div>
            </div>
        </nav>

        <NuxtPage />

        <footer class="bg-red-500 text-white py-10 mt-auto">
            <div class="flex items-center justify-center pb-5">
                <img src="/emblem_logotype-b.svg" alt="Logo" class="h-10 w-auto object-contain" />
            </div>

            <div class="container mx-auto px-4 text-center">
                <div class="flex justify-center space-x-6 mb-6">
                    <NuxtLink to="/" class="hover:text-white transition">Service</NuxtLink>
                    <NuxtLink to="/" class="hover:text-white transition">Policy</NuxtLink>
                    <NuxtLink to="/" class="hover:text-white transition">contact</NuxtLink>
                </div>

                <hr class="border-white opacity-50 mb-6" />

                <p class="text-sm">© 2026 JVA All rights reserved.</p>
            </div>
        </footer>
    </div>
</template>
