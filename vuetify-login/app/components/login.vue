<script setup>
import { ref } from 'vue'

const showPassword = ref(false)
const password = ref('')
</script>

<template>

    <v-container class="py-12">
        <div class="flex flex-col items-center gap-6">
            <h1 class="text-4xl font-bold tracking-tight">Login</h1>

            <v-text-field clearable label="Email" class="w-100" id="email" />
            <v-text-field v-model="password" :append-inner-icon="showPassword ? 'mdi-eye' : 'mdi-eye-off'"
                :type="showPassword ? 'text' : 'password'" label="Password" class="w-100" id="password" 
                @click:append-inner="showPassword = !showPassword"/>

            <v-btn prepend-icon="mdi-check-circle">
                Entrar
            </v-btn>
        </div>

    </v-container>

</template>
