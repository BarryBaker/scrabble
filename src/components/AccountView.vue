<template>
  <main class="account-page">
    <nav class="account-page-actions" aria-label="Account actions">
      <button type="button" class="account-page-button back" @click="$emit('back')">
        <i class="fas fa-arrow-left" aria-hidden="true"></i>
        Back to main page
      </button>
      <button
        type="button"
        class="account-page-button"
        aria-haspopup="dialog"
        :disabled="busy"
        @click="$emit('settings')"
      >
        Settings
      </button>
      <button
        type="button"
        class="account-page-button"
        :disabled="busy"
        @click="$emit('log-out')"
      >
        Log out
      </button>
    </nav>

    <div class="account-profile">
      <h1>{{ username }}</h1>
      <p class="account-rating">Elo <strong>{{ elo }}</strong></p>
    </div>

    <slot />
  </main>
</template>

<script>
  export default {
    name: "AccountView",
    props: {
      username: { type: String, required: true },
      elo: { type: Number, default: 1000 },
      busy: Boolean,
    },
    emits: ["back", "settings", "log-out"],
  };
</script>

<style scoped>
  .account-page {
    width: 100%;
    max-width: 868px;
    min-height: 100vh;
    margin: 0 auto;
    padding: clamp(24px, 7vw, 64px) 24px 48px;
  }

  .account-page-actions {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .account-page-button {
    display: inline-flex;
    align-items: center;
    gap: 7px;
    min-height: 40px;
    padding: 0 12px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #1e293b;
    color: #f1f5f9;
    font: 600 13px "Inter", sans-serif;
    white-space: nowrap;
    cursor: pointer;
  }

  .back {
    margin-right: auto;
  }

  .account-page-button:hover:not(:disabled) {
    background: #334155;
  }

  .account-page-button:focus-visible {
    outline: 2px solid #818cf8;
    outline-offset: 3px;
  }

  .account-page-button:disabled {
    opacity: 0.6;
    cursor: wait;
  }

  .account-profile {
    display: flex;
    align-items: baseline;
    gap: 16px;
    margin-bottom: 32px;
    padding: 32px 0 24px;
    border-bottom: 1px solid #334155;
  }

  .account-profile h1 {
    min-width: 0;
    margin: 0;
    color: #f1f5f9;
    font-size: clamp(26px, 5vw, 40px);
    line-height: 1.15;
    overflow-wrap: anywhere;
  }

  .account-rating {
    margin: 0;
    color: #cbd5e1;
    font-size: 15px;
    white-space: nowrap;
  }

  .account-rating strong {
    color: #fbbf24;
    font-variant-numeric: tabular-nums;
  }

  @media (max-width: 400px) {
    .account-page {
      padding-right: 12px;
      padding-left: 12px;
    }

    .account-page-button {
      padding: 0 8px;
    }
  }
</style>
