<template>
  <main class="replay-view" aria-label="Game replay">
    <div class="replay-actions">
      <button type="button" class="quit-replay" @click="$emit('quit')">
        <i class="fas fa-arrow-left" aria-hidden="true"></i>
        Quit replay
      </button>
    </div>
    <section
      v-if="finalPlayers.length"
      class="replay-final"
      aria-labelledby="replay-final-heading"
    >
      <h2 id="replay-final-heading">Final result</h2>
      <ul class="replay-final-scores" role="list">
        <li v-for="player in finalPlayers" :key="player.username">
          <span>{{ player.username }}</span>
          <strong>{{ player.points }}</strong>
        </li>
      </ul>
    </section>

    <p v-if="error" class="replay-status" role="alert">{{ error }}</p>
    <p v-else-if="moves === null" class="replay-status" role="status">
      Loading moves...
    </p>
    <p v-else-if="!moves.length" class="replay-status">
      No moves were recorded.
    </p>
    <div v-else class="replay-layout">
      <nav class="replay-moves" aria-labelledby="replay-moves-heading">
        <div class="replay-moves-header">
          <h2 id="replay-moves-heading">Moves</h2>
          <button
            type="button"
            class="replay-move-arrow"
            aria-label="Next move"
            :disabled="selectedMoveNumber >= moves.length"
            @click="stepMove(1)"
          >
            <i class="fas fa-arrow-down" aria-hidden="true"></i>
          </button>
          <button
            type="button"
            class="replay-move-arrow"
            aria-label="Previous move"
            :disabled="selectedMoveNumber === 1"
            @click="stepMove(-1)"
          >
            <i class="fas fa-arrow-up" aria-hidden="true"></i>
          </button>
        </div>
        <ol ref="moveList" class="replay-move-list" role="list">
          <li v-for="number in moves.length" :key="number">
            <button
              type="button"
              class="replay-move"
              :aria-pressed="selectedMoveNumber === number"
              @click="selectedMoveNumber = number"
            >
              Move {{ number }}
            </button>
          </li>
        </ol>
      </nav>

      <div class="replay-position">
        <ScrabbleBoard
          :board="board"
          :players="players"
          :scores="scores"
          :last-packedids="[]"
          read-only
        />
        <div class="replay-racks" aria-label="Player racks" role="group">
          <section
            v-for="{ player, tiles } in racks"
            :key="player"
            class="replay-rack"
          >
            <h3>{{ player }}</h3>
            <div v-if="tiles.length" class="replay-rack-tiles">
              <LetterTile
                v-for="tile in tiles"
                :key="tile.id"
                :id="tile.id"
                :letter="tile.letter"
                :points="tile.points"
                confirmed
              />
            </div>
            <p v-else class="replay-empty-rack">Empty rack</p>
          </section>
        </div>
      </div>
    </div>
  </main>
</template>

<script>
  import LetterTile from "./LetterTile.vue";
  import ScrabbleBoard from "./ScrabbleBoard.vue";

  const boardSize = 15;
  // The starting board is mirrored horizontally and vertically about its center.
  const premiumCells = [
    { 0: "triple-word", 3: "double-letter", 7: "triple-word" },
    { 1: "double-word", 5: "triple-letter" },
    { 2: "double-word", 6: "double-letter" },
    { 0: "double-letter", 3: "double-word", 7: "double-letter" },
    { 4: "double-word" },
    { 1: "triple-letter", 5: "triple-letter" },
    { 2: "double-letter", 6: "double-letter" },
    { 0: "triple-word", 3: "double-letter", 7: "double-word" },
  ];

  export default {
    name: "ReplayView",
    components: { LetterTile, ScrabbleBoard },
    emits: ["quit"],
    props: {
      game: {
        type: Object,
        default: null,
      },
      moves: {
        type: Array,
        default: null,
      },
      error: String,
    },
    data() {
      return { selectedMoveNumber: 1 };
    },
    computed: {
      selectedMove() {
        return this.moves?.[this.selectedMoveNumber - 1];
      },
      tiles() {
        return (this.selectedMove?.letters ?? []).map((tile, index) => ({
          ...tile,
          id: index,
        }));
      },
      board() {
        const board = Array.from({ length: boardSize }, (_, row) => {
          const mirroredRow = Math.min(row, boardSize - 1 - row);
          return Array.from({ length: boardSize }, (_, column) => {
            const mirroredColumn = Math.min(column, boardSize - 1 - column);
            return { text: premiumCells[mirroredRow][mirroredColumn] ?? "" };
          });
        });

        for (const tile of this.tiles) {
          const position = /^board-(\d+)-(\d+)$/.exec(tile.place);
          if (!position) continue;

          const row = Number(position[1]);
          const column = Number(position[2]);
          if (board[row]?.[column]) {
            board[row][column] = { ...tile, confirmed: true };
          }
        }
        return board;
      },
      players() {
        return (this.game?.players ?? []).map((player) => player.username);
      },
      scores() {
        return this.selectedMove?.scores ?? {};
      },
      racks() {
        return this.players.map((player) => ({
          player,
          tiles: this.tiles.filter((tile) => tile.place === `player-${player}`),
        }));
      },
      finalPlayers() {
        return [...(this.game?.players ?? [])].sort(
          (a, b) => b.points - a.points,
        );
      },
    },
    watch: {
      moves() {
        this.selectedMoveNumber = 1;
      },
    },
    methods: {
      stepMove(step) {
        const moveNumber = this.selectedMoveNumber + step;
        if (moveNumber < 1 || moveNumber > this.moves.length) return;

        this.selectedMoveNumber = moveNumber;
        this.$nextTick(() => {
          this.$refs.moveList
            ?.querySelector('[aria-pressed="true"]')
            ?.scrollIntoView({ block: "nearest" });
        });
      },
    },
  };
</script>

<style scoped>
  .replay-view {
    width: min(100%, 804px);
    margin: 0 auto;
    padding: 28px 12px;
  }

  .replay-actions,
  .replay-final,
  .replay-status {
    margin-bottom: 18px;
  }

  .quit-replay,
  .replay-move-arrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    min-height: 36px;
    padding: 0 12px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #1e293b;
    color: #f1f5f9;
    font: inherit;
    font-size: 13px;
    font-weight: 600;
    cursor: pointer;
  }

  .quit-replay:hover,
  .replay-move-arrow:hover:not(:disabled) {
    background: #334155;
  }

  .quit-replay:focus-visible,
  .replay-move-arrow:focus-visible,
  .replay-move:focus-visible {
    outline: 2px solid #818cf8;
    outline-offset: 3px;
  }

  .replay-final {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    gap: 10px 16px;
    padding: 12px;
    border: 1px solid #475569;
    border-radius: 10px;
    background: #1e293b;
  }

  .replay-final h2,
  .replay-moves h2 {
    margin: 0;
    font-size: 15px;
    color: #f1f5f9;
  }

  .replay-final-scores,
  .replay-move-list {
    margin: 0;
    padding: 0;
    list-style: none;
  }

  .replay-final-scores {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    font-size: 14px;
  }

  .replay-final-scores li {
    display: flex;
    gap: 6px;
    padding: 4px 8px;
    border-radius: 6px;
    background: rgba(99, 102, 241, 0.15);
    overflow-wrap: anywhere;
  }

  .replay-final-scores strong {
    color: #fbbf24;
    font-variant-numeric: tabular-nums;
  }

  .replay-layout {
    display: grid;
    grid-template-columns: minmax(0, 148px) minmax(0, 616px);
    align-items: start;
    justify-content: center;
    gap: 16px;
  }

  .replay-moves-header {
    display: flex;
    align-items: center;
    gap: 8px;
  }

  .replay-move-arrow {
    justify-content: center;
    width: 36px;
    padding: 0;
  }

  .replay-move-arrow:disabled {
    opacity: 0.45;
    cursor: default;
  }

  .replay-move-list {
    display: grid;
    gap: 6px;
    max-height: min(68vh, 590px);
    margin-top: 6px;
    padding: 4px;
    overflow-y: auto;
  }

  .replay-move {
    width: 100%;
    min-height: 36px;
    padding: 6px 12px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: #1e293b;
    color: #e2e8f0;
    font: 600 13px "Inter", sans-serif;
    text-align: left;
    cursor: pointer;
  }

  .replay-move:hover {
    background: #334155;
  }

  .replay-move[aria-pressed="true"] {
    border-color: #a5b4fc;
    background: #3730a3;
    color: #fff;
  }

  .replay-position :deep(.player-grid) {
    width: 100%;
  }

  .replay-position :deep(.player-slot:empty) {
    display: none;
  }

  .replay-racks {
    --hand-tile-size: clamp(24px, 5vw, 36px);
    --hand-tile-font: clamp(14px, 3vw, 18px);
    --hand-tile-radius: 5px;
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 8px;
    margin-top: 12px;
  }

  .replay-rack {
    padding: 8px;
    border: 1px solid #475569;
    border-radius: 8px;
    background: rgba(15, 23, 42, 0.6);
  }

  .replay-rack h3,
  .replay-empty-rack {
    margin: 0 0 8px;
    font-size: 13px;
    overflow-wrap: anywhere;
  }

  .replay-empty-rack {
    margin-bottom: 0;
    color: #94a3b8;
  }

  .replay-rack-tiles {
    display: flex;
    flex-wrap: wrap;
    gap: 3px;
  }

  .replay-rack-tiles :deep(.tile) {
    margin: 0;
    cursor: default;
    transform: none;
  }

  @media (max-width: 803px) {
    .replay-layout {
      grid-template-columns: minmax(0, 616px);
    }

    .replay-move-list {
      max-height: 126px;
    }

    .replay-position {
      --cell-size: min(40px, calc((100vw - 40px) / 15));
      --board-tile-size: calc(var(--cell-size) - 2px);
    }
  }
</style>
