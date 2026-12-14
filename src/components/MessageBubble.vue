<template>
  <Teleport to="body">
    <div class="message-overlay" role="status">
      <div v-if="message" class="message-bubble">{{ message }}</div>
    </div>
  </Teleport>
</template>

<script>
  export default {
    name: "MessageBubble",
    data() {
      return {
        message: "",
        hideTimer: null,
      };
    },
    methods: {
      show(message) {
        clearTimeout(this.hideTimer);
        this.message = message;
        this.hideTimer = setTimeout(() => {
          this.message = "";
          this.hideTimer = null;
        }, 5000);
      },
    },
    beforeUnmount() {
      clearTimeout(this.hideTimer);
    },
  };
</script>

<style scoped>
  .message-overlay {
    position: fixed;
    top: calc(12px + env(safe-area-inset-top, 0px));
    left: 16px;
    right: 16px;
    z-index: 300;
    display: flex;
    justify-content: center;
    pointer-events: none;
  }

  .message-bubble {
    position: relative;
    max-width: 32rem;
    padding: 12px 18px;
    border: 1px solid #34d399;
    border-radius: 14px;
    background: #065f46;
    color: #ecfdf5;
    box-shadow: 0 8px 24px rgba(0, 0, 0, 0.3);
    font: 600 0.9375rem / 1.4 "Inter", sans-serif;
    overflow-wrap: anywhere;
    text-align: center;
  }

  .message-bubble::after {
    content: "";
    position: absolute;
    top: 100%;
    left: 50%;
    width: 10px;
    height: 10px;
    border-right: 1px solid #34d399;
    border-bottom: 1px solid #34d399;
    background: inherit;
    transform: translate(-50%, -50%) rotate(45deg);
  }
</style>
