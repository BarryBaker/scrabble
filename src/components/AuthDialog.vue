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

<style scoped src="./auth-dialog.css"></style>
