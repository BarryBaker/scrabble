<template>
  <Teleport to="body">
    <dialog
      ref="dialog"
      class="auth-dialog"
      aria-labelledby="auth-title"
      @cancel.prevent="$emit('dismiss')"
    >
      <div class="auth-heading">
        <h2 id="auth-title">{{ title }}</h2>
        <button
          type="button"
          class="auth-close"
          aria-label="Close dialog"
          :disabled="busy"
          @click="$emit('dismiss')"
        >
          &times;
        </button>
      </div>
      <form class="auth-form" @submit.prevent="submit">
        <label for="auth-username">Username</label>
        <input
          id="auth-username"
          v-model="username"
          name="username"
          autocomplete="username"
          :aria-describedby="signingUp ? 'auth-username-help' : undefined"
          autofocus
          required
        />
        <p v-if="signingUp" id="auth-username-help" class="auth-help">
          3–32 characters. Use letters, numbers, spaces, underscores, or hyphens.
        </p>

        <label for="auth-password">Password</label>
        <input
          id="auth-password"
          v-model="password"
          type="password"
          name="password"
          :autocomplete="signingUp ? 'new-password' : 'current-password'"
          :aria-describedby="signingUp ? 'auth-password-help' : undefined"
          required
        />
        <p v-if="signingUp" id="auth-password-help" class="auth-help">
          Use 8–128 characters.
        </p>

        <template v-if="signingUp">
          <label for="auth-password-confirmation">Confirm password</label>
          <input
            id="auth-password-confirmation"
            v-model="confirmPassword"
            type="password"
            name="confirm-password"
            autocomplete="new-password"
            required
          />
        </template>

        <p v-if="formError || error" class="auth-error" role="alert">
          {{ formError || error }}
        </p>
        <button
          type="submit"
          class="btn btn-primary"
          :disabled="busy || !connected"
        >
          {{ busy ? (signingUp ? "Signing up…" : "Logging in…") : title }}
        </button>
      </form>
    </dialog>
  </Teleport>
</template>

<script>
  export default {
    name: "AuthDialog",
    props: {
      mode: { type: String, required: true },
      error: { type: String, default: "" },
      connected: Boolean,
      busy: Boolean,
    },
    emits: ["dismiss", "submit"],
    data() {
      return {
        username: "",
        password: "",
        confirmPassword: "",
        formError: "",
      };
    },
    computed: {
      signingUp() {
        return this.mode === "sign-up";
      },
      title() {
        return this.signingUp ? "Sign up" : "Log in";
      },
    },
    mounted() {
      this.$refs.dialog.showModal();
    },
    beforeUnmount() {
      this.$refs.dialog.close();
    },
    methods: {
      submit() {
        if (this.busy || !this.connected) return;

        this.formError = "";
        const username = this.username.trim();
        if (!username) {
          this.formError = "Enter your username.";
          return;
        }

        const fields = { username, password: this.password };
        if (this.signingUp) {
          if (this.password !== this.confirmPassword) {
            this.formError = "Passwords do not match.";
            return;
          }
          fields.confirmPassword = this.confirmPassword;
        }
        this.$emit("submit", fields);
      },
    },
  };
</script>

<style scoped>
  .auth-dialog {
    width: min(440px, calc(100% - 32px));
    max-height: calc(100% - 32px);
    padding: clamp(18px, 5vw, 28px);
    overflow: auto;
    border: 1px solid #475569;
    border-radius: 18px;
    background: #1e293b;
    color: #e2e8f0;
    color-scheme: dark;
    box-shadow: 0 24px 60px rgba(0, 0, 0, 0.45);
    font-family: "Inter", -apple-system, BlinkMacSystemFont, sans-serif;
  }

  .auth-dialog::backdrop {
    background: rgba(2, 6, 23, 0.75);
  }

  .auth-heading {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 12px;
    margin-bottom: 20px;
  }

  .auth-heading h2 {
    margin: 0;
    color: #f8fafc;
    font-size: 24px;
  }

  .auth-close {
    width: 36px;
    height: 36px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #0f172a;
    color: inherit;
    font: inherit;
    font-size: 22px;
    cursor: pointer;
  }

  .auth-close:hover:not(:disabled) {
    background: #334155;
  }

  .auth-close:disabled {
    opacity: 0.6;
    cursor: wait;
  }

  .auth-form {
    display: grid;
    gap: 6px;
  }

  .auth-form label {
    font-size: 14px;
    font-weight: 600;
  }

  .auth-form label:not(:first-child) {
    margin-top: 10px;
  }

  .auth-form input,
  .auth-form select {
    min-width: 0;
    min-height: 44px;
    padding: 10px 12px;
    border: 1px solid #475569;
    border-radius: 9px;
    background: #0f172a;
    color: #f8fafc;
    font: inherit;
    font-size: 16px;
  }

  .auth-form input:focus,
  .auth-form select:focus {
    outline: 2px solid #818cf8;
    outline-offset: 1px;
  }

  .auth-help,
  .auth-error {
    margin: 0;
    font-size: 13px;
    line-height: 1.4;
  }

  .auth-help {
    color: #cbd5e1;
  }

  .auth-error {
    margin-top: 6px;
    color: #fda4af;
  }

  .auth-form button[type="submit"] {
    margin-top: 12px;
  }
</style>
