<script setup lang="ts">
import type { AuthFormField, FormSubmitEvent } from '@nuxt/ui'
import * as z from 'zod'

const toast = useToast()

type AuthenticationMode = 'login' | 'register'
const authMode = ref<AuthenticationMode>('login')

const baseFormSchema = z.object({
  email: z.email('Invalid email'),
  password: z.string('Password is required').min(8, 'Must be at least 8 characters'),
})

const registerFormSchema = z.object({
  ...baseFormSchema.shape,
  name: z.string('Name is required').min(1, 'Must be at least 1 character long'),
})

type LoginSchema = z.output<typeof baseFormSchema>
type RegisterSchema = z.output<typeof registerFormSchema>

const formSchema = computed(() =>
  authMode.value === 'login' ? baseFormSchema : registerFormSchema,
)

const baseFields: AuthFormField[] = [
  { name: 'email', type: 'email', label: 'Email', placeholder: 'Enter your email', required: true },
  { name: 'password', type: 'password', label: 'Password', placeholder: 'Enter your password', required: true },
]

const fields = computed<AuthFormField[]>(() =>
  authMode.value === 'login'
    ? baseFields
    : [
        { name: 'name', type: 'name', label: 'Name', placeholder: 'Enter your name', required: true },
        ...baseFields,
      ],
)

async function onSubmit(payload: FormSubmitEvent<LoginSchema | RegisterSchema>) {
  const { error } = authMode.value === 'login'
    ? await authClient.signIn.email(baseFormSchema.parse(payload.data))
    : await authClient.signUp.email(registerFormSchema.parse(payload.data))

  if (error) {
    toast.add({
      title: 'Error',
      description: error.message,
      color: 'error',
    })
    return
  }
  // Invalidate cached session so middleware's useSession(useFetch) refetches
  await refreshNuxtData()
  navigateTo('/')
}
</script>

<template>
  <div class="flex flex-col items-center justify-center gap-4 p-4 h-full min-h-dvh">
    <UPageCard class="w-full max-w-md">
      <UAuthForm
        :schema="formSchema"
        title="Login"
        description="Enter your credentials to access your account."
        icon="i-lucide-user"
        :fields
        @submit="onSubmit"
      />
      <USeparator />
      <UButton variant="link" class="mx-auto" @click="authMode = authMode === 'login' ? 'register' : 'login'">
        Don't have an account? Sign up here
      </UButton>
    </UPageCard>
  </div>
</template>
