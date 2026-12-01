<script setup lang="ts">
import { MOCK_USER_EMAIL } from '@/mocks/onboardingUser';
</script>

<template>
  <div class="flex flex-col items-start gap-[var(--space-2)] text-left">
    <h2
      class="m-0 text-[length:var(--space-5)] font-[number:var(--weight-bold)] leading-[var(--leading-snug)] text-[color:var(--text-strong)]"
    >
      Prazo de análise cadastral: até 5 dias úteis
    </h2>
    <p
      class="m-0 text-[length:var(--text-base)] leading-[var(--leading-body)] text-[color:var(--text-muted)]"
    >
      Agradecemos por escolher a Ceres para abrir a sua conta. Dentro deste prazo, enviaremos a devolutiva sobre a abertura da sua conta no e-mail
      <strong class="font-[number:var(--weight-bold)] text-[color:var(--text-strong)]">{{ MOCK_USER_EMAIL }}</strong>.
    </p>
  </div>
</template>
