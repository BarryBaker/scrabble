<template>
  <section class="game-history" aria-labelledby="game-history-heading">
    <h2 id="game-history-heading">Game history</h2>
    <div class="history-table">
      <table aria-labelledby="game-history-heading">
        <thead>
          <tr>
            <th scope="col">Date</th>
            <th scope="col">Result</th>
          </tr>
        </thead>
        <tbody>
          <tr v-if="error || loading || !pageGames.length">
            <td class="history-empty" colspan="2">
              <span v-if="error" role="alert">{{ error }}</span>
              <span v-else-if="loading" role="status">Loading games...</span>
              <span v-else>No games to show yet.</span>
            </td>
          </tr>
          <tr
            v-for="game in pageGames"
            :key="game.id"
            class="history-game"
            @click="$emit('select-game', game)"
          >
            <td>
              <button
                type="button"
                class="replay-link"
                :aria-label="`Open replay for ${formatDate(game.date)}`"
                @click.stop="$emit('select-game', game)"
              >
                <time :datetime="game.date">{{ formatDate(game.date) }}</time>
              </button>
            </td>
            <td>
              <ul class="game-result" aria-label="Final scores" role="list">
                <li
                  v-for="player in playersByPoints(game.players)"
                  :key="player.username"
                >
                  <span>{{ player.username }}</span>
                  <strong>{{ player.points }}</strong>
                </li>
              </ul>
            </td>
          </tr>
        </tbody>
      </table>
    </div>
    <nav
      v-if="pageCount > 1"
      class="history-pages"
      aria-label="Game history pages"
    >
      <button
        type="button"
        aria-label="Newer games"
        :disabled="page === 1"
        @click="page--"
      >
        <i class="fas fa-arrow-left" aria-hidden="true"></i>
      </button>
      <span role="status">Page {{ page }} of {{ pageCount }}</span>
      <button
        type="button"
        aria-label="Older games"
        :disabled="page === pageCount"
        @click="page++"
      >
        <i class="fas fa-arrow-right" aria-hidden="true"></i>
      </button>
    </nav>
  </section>
</template>

<script>
  const gamesPerPage = 20;

  export default {
    name: "AccountGameHistory",
    emits: ["request-games", "select-game"],
    props: {
      // Completed games: { id, date: ISO timestamp, players: [{ username, points }] }.
      games: {
        type: Array,
        default: () => [],
      },
      loading: Boolean,
      error: String,
    },
    data() {
      return { page: 1 };
    },
    computed: {
      sortedGames() {
        return [...this.games].sort(
          (a, b) => Date.parse(b.date) - Date.parse(a.date),
        );
      },
      pageCount() {
        return Math.max(1, Math.ceil(this.games.length / gamesPerPage));
      },
      pageGames() {
        const first = (this.page - 1) * gamesPerPage;
        return this.sortedGames.slice(first, first + gamesPerPage);
      },
    },
    watch: {
      pageCount(count) {
        this.page = Math.min(this.page, count);
      },
    },
    mounted() {
      this.$emit("request-games");
    },
    methods: {
      playersByPoints(players) {
        return [...players].sort((a, b) => b.points - a.points);
      },
      formatDate(value) {
        const date = new Date(value);
        const twoDigits = (number) => String(number).padStart(2, "0");
        const month = twoDigits(date.getMonth() + 1);
        const day = twoDigits(date.getDate());
        const hour = twoDigits(date.getHours());
        const minute = twoDigits(date.getMinutes());
        return `${date.getFullYear()}-${month}-${day} ${hour}:${minute}`;
      },
    },
  };
</script>

<style scoped>
  h2 {
    margin: 0 0 14px;
    color: #f1f5f9;
    font-size: 20px;
  }

  .history-table {
    overflow: hidden;
    border: 1px solid rgba(148, 163, 184, 0.22);
    border-radius: 12px;
    background: rgba(15, 23, 42, 0.38);
  }

  table {
    width: 100%;
    border-collapse: collapse;
    text-align: left;
  }

  th,
  td {
    padding: 12px 16px;
  }

  th {
    background: rgba(51, 65, 85, 0.5);
    color: #e2e8f0;
    font-size: 13px;
  }

  td {
    border-top: 1px solid rgba(148, 163, 184, 0.16);
    font-size: 14px;
  }

  th:first-child {
    width: 1%;
  }

  .history-empty {
    padding: 24px 16px;
    color: #94a3b8;
    text-align: center;
  }

  .history-game {
    cursor: pointer;
  }

  .history-game:hover,
  .history-game:focus-within {
    background: rgba(51, 65, 85, 0.45);
  }

  .replay-link {
    padding: 4px 0;
    border: 0;
    background: transparent;
    color: #bfdbfe;
    font: inherit;
    font-variant-numeric: tabular-nums;
    text-align: left;
    text-decoration: underline;
    text-underline-offset: 3px;
    white-space: nowrap;
    cursor: pointer;
  }

  .replay-link:focus-visible,
  .history-pages button:focus-visible {
    outline: 2px solid #818cf8;
    outline-offset: 3px;
  }

  .game-result {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    padding: 0;
    margin: 0;
    list-style: none;
  }

  .game-result li {
    display: flex;
    align-items: baseline;
    gap: 6px;
    max-width: 100%;
    padding: 4px 8px;
    border-radius: 6px;
    background: rgba(99, 102, 241, 0.15);
  }

  .game-result span {
    overflow-wrap: anywhere;
  }

  .game-result strong {
    color: #c4b5fd;
    white-space: nowrap;
  }

  .history-pages {
    display: flex;
    justify-content: center;
    align-items: center;
    gap: 12px;
    margin-top: 14px;
    color: #cbd5e1;
    font-size: 13px;
  }

  .history-pages button {
    width: 36px;
    height: 36px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #1e293b;
    color: inherit;
    cursor: pointer;
  }

  .history-pages button:hover:not(:disabled) {
    background: #334155;
  }

  .history-pages button:disabled {
    opacity: 0.45;
    cursor: default;
  }

  @media (max-width: 480px) {
    th,
    td {
      padding: 10px 8px;
    }

    td {
      font-size: 13px;
    }
  }
</style>
