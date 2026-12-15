<template>
  <Teleport to="body">
    <dialog
      ref="dialog"
      class="auth-dialog settings-dialog"
      aria-labelledby="settings-title"
      @cancel.prevent="dismiss"
    >
      <div class="auth-heading">
        <h2 id="settings-title">Settings</h2>
        <button
          type="button"
          class="auth-close"
          aria-label="Close settings"
          :disabled="busy"
          @click="dismiss"
        >
          &times;
        </button>
      </div>

      <form class="auth-form" @submit.prevent="submit">
        <label for="settings-username">Username</label>
        <input
          id="settings-username"
          v-model="newUsername"
          name="username"
          autocomplete="username"
          aria-describedby="settings-username-help"
          :disabled="busy"
          autofocus
          required
        />
        <p id="settings-username-help" class="auth-help">
          3–32 characters. Start with a letter or number. Spaces, underscores,
          and hyphens are allowed.
        </p>

        <label for="settings-new-password">New password</label>
        <input
          id="settings-new-password"
          v-model="newPassword"
          type="password"
          name="new-password"
          autocomplete="new-password"
          aria-describedby="settings-password-help"
          :disabled="busy"
        />
        <p id="settings-password-help" class="auth-help">
          Use 8–128 characters, or leave blank to keep your password.
        </p>

        <template v-if="newPassword">
          <label for="settings-current-password">Current password</label>
          <input
            id="settings-current-password"
            v-model="currentPassword"
            type="password"
            name="current-password"
            autocomplete="current-password"
            :disabled="busy"
            required
          />

          <label for="settings-confirm-password">Confirm new password</label>
          <input
            id="settings-confirm-password"
            v-model="confirmPassword"
            type="password"
            name="confirm-password"
            autocomplete="new-password"
            :disabled="busy"
            required
          />
        </template>

        <p v-if="formError || error" class="auth-error" role="alert">
          {{ formError || error }}
        </p>
        <button type="submit" class="btn btn-primary" :disabled="busy || !connected">
          {{ busy ? "Saving…" : "Save changes" }}
        </button>
      </form>
    </dialog>
  </Teleport>
</template>

<script>
  export default {
    name: "AccountSettingsDialog",
    props: {
      username: { type: String, required: true },
      connected: Boolean,
      busy: Boolean,
      error: { type: String, default: "" },
    },
    emits: ["dismiss", "submit"],
    data() {
      return {
        newUsername: this.username,
        currentPassword: "",
        newPassword: "",
        confirmPassword: "",
        formError: "",
      };
    },
    watch: {
      username(username, previousUsername) {
        if (this.newUsername === previousUsername) this.newUsername = username;
      },
    },
    mounted() {
      this.$refs.dialog.showModal();
    },
    beforeUnmount() {
      this.$refs.dialog.close();
    },
    methods: {
      dismiss() {
        if (!this.busy) this.$emit("dismiss");
      },
      submit() {
        if (this.busy || !this.connected) return;

        this.formError = "";
        const username = this.newUsername.trim().normalize("NFC");
        if (!/^[\p{L}\p{N}][\p{L}\p{M}\p{N} _-]{2,31}$/u.test(username)) {
          this.formError = "Enter a valid username with 3–32 characters.";
          return;
        }

        if (!this.newPassword) {
          if (username === this.username) {
            this.formError = "Change your username or enter a new password.";
            return;
          }
          this.$emit("submit", { username });
          return;
        }

        if (!this.currentPassword) {
          this.formError = "Enter your current password.";
          return;
        }
        if (this.newPassword !== this.confirmPassword) {
          this.formError = "Passwords do not match.";
          return;
        }
        const length = Array.from(this.newPassword).length;
        if (length < 8 || length > 128) {
          this.formError = "Use 8–128 characters for your new password.";
          return;
        }

        this.$emit("submit", {
          username,
          currentPassword: this.currentPassword,
          password: this.newPassword,
          confirmPassword: this.confirmPassword,
        });
      },
    },
  };
</script>

<style scoped src="./auth-dialog.css"></style>
