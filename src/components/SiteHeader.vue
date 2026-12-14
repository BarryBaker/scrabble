<template>
  <header class="site-header">
    <div class="header-inner">
      <div class="logo" @click="$emit('go-home')">
        <span class="logo-icon">S</span>
        <span class="logo-text">Scrabble</span>
      </div>
      <div class="header-account">
        <p v-if="user?.username" class="header-identity" aria-live="polite">
          {{ user.type === "registered" ? "Logged in as" : "Guest as" }}
          <strong :title="user.username">{{ user.username }}</strong>
        </p>
        <div class="account-actions">
          <button
            v-if="user?.type === 'registered'"
            type="button"
            class="account-button"
            :disabled="authBusy"
            @click="$emit('log-out')"
          >
            Log out
          </button>
          <template v-else>
            <button
              type="button"
              class="account-button account-button-primary"
              :disabled="authBusy"
              aria-haspopup="dialog"
              @click="$emit('sign-up')"
            >
              Sign up
            </button>
            <button
              type="button"
              class="account-button"
              :disabled="authBusy"
              aria-haspopup="dialog"
              @click="$emit('log-in')"
            >
              Log in
            </button>
          </template>
        </div>
      </div>
    </div>
  </header>
</template>

<script>
  export default {
    name: "SiteHeader",
    emits: ["go-home", "sign-up", "log-in", "log-out"],
    props: {
      user: {
        type: Object,
        default: null,
      },
      authBusy: Boolean,
    },
  };
</script>

<style scoped>
  .site-header {
    width: 100%;
    padding: 0 24px;
    position: fixed;
    top: 0;
    left: 0;
    z-index: 50;
    background: rgba(15, 23, 42, 0.85);
    backdrop-filter: blur(16px);
    -webkit-backdrop-filter: blur(16px);
    border-bottom: 1px solid rgba(148, 163, 184, 0.08);
  }

  .header-inner {
    max-width: 1100px;
    margin: 0 auto;
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 16px;
    height: 60px;
  }

  .logo {
    display: flex;
    flex-shrink: 0;
    align-items: center;
    gap: 10px;
    cursor: pointer;
    user-select: none;
  }

  .logo-icon {
    width: 36px;
    height: 36px;
    display: flex;
    align-items: center;
    justify-content: center;
    background: linear-gradient(135deg, #f59e0b, #f97316);
    color: #fff;
    font-weight: 800;
    font-size: 18px;
    border-radius: 8px;
    font-family: "Inter", sans-serif;
    box-shadow: 0 2px 8px rgba(245, 158, 11, 0.35);
  }

  .logo-text {
    font-size: 20px;
    font-weight: 700;
    color: #f1f5f9;
    letter-spacing: -0.02em;
  }

  .header-account {
    display: flex;
    align-items: center;
    justify-content: flex-end;
    gap: 12px;
    min-width: 0;
  }

  .header-identity {
    min-width: 0;
    margin: 0;
    overflow: hidden;
    color: #94a3b8;
    font-size: 14px;
    text-align: right;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .header-identity strong {
    color: #f1f5f9;
    font-weight: 600;
  }

  .account-actions {
    display: flex;
    flex-shrink: 0;
    gap: 6px;
  }

  .account-button {
    min-height: 36px;
    padding: 0 12px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #1e293b;
    color: #f1f5f9;
    font: 600 13px "Inter", sans-serif;
    white-space: nowrap;
    cursor: pointer;
  }

  .account-button-primary {
    border-color: #818cf8;
    background: #4338ca;
  }

  .account-button:hover:not(:disabled) {
    background: #334155;
  }

  .account-button-primary:hover:not(:disabled) {
    background: #4f46e5;
  }

  .account-button:disabled {
    opacity: 0.6;
    cursor: wait;
  }

  @media (max-width: 632px) {
    .site-header {
      padding: 0 12px;
    }

    .header-inner {
      gap: 8px;
    }

    .logo-text {
      font-size: 17px;
    }

    .header-account {
      flex-direction: column;
      align-items: flex-end;
      gap: 4px;
    }

    .header-identity {
      max-width: 100%;
      font-size: 12px;
    }

    .account-button {
      padding: 0 9px;
    }
  }
</style>
