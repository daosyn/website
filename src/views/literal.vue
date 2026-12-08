<template>
  <div class="literal-view">
    <loader v-if="loading" />

    <div v-else-if="error || books.length === 0" class="status-box">
      <p class="status-text">
        {{ error ? "could not load literal shelf" : "not currently reading anything" }}
      </p>
      <a
        href="https://literal.club/daosyn"
        target="_blank"
        rel="noopener noreferrer"
        class="profile-link"
      >
        view @daosyn on literal
      </a>
    </div>

    <div v-else class="shelf">
      <h1 class="heading">
        <a
          href="https://literal.club/daosyn"
          target="_blank"
          rel="noopener noreferrer"
        >
          currently reading
        </a>
      </h1>

      <div :class="['books', { single: books.length === 1 }]">
        <a
          v-for="book in books"
          :key="book.id"
          :href="
            book.slug
              ? `https://literal.club/book/${book.slug}`
              : 'https://literal.club/daosyn'
          "
          target="_blank"
          rel="noopener noreferrer"
          class="book-card"
        >
          <img
            v-if="book.cover"
            :src="book.cover"
            :alt="`${book.title} cover`"
            class="cover"
          />
          <span class="title">{{ book.title }}</span>
          <span v-if="book.authors?.length" class="author">
            {{ book.authors.map((a) => a.name).join(", ") }}
          </span>
        </a>
      </div>
    </div>
  </div>
</template>

<script>
import loader from "@/components/loader.vue";

const LITERAL_GRAPHQL_URL = "https://literal.club/graphql/";
const LITERAL_HANDLE = "daosyn";

const PROFILE_QUERY = `
  query GetProfileId($handle: String!) {
    profileByHandle(handle: $handle) {
      id
    }
  }
`;

const BOOKS_QUERY = `
  query GetCurrentlyReading($profileId: String!) {
    booksByReadingStateAndProfile(
      profileId: $profileId
      readingStatus: IS_READING
      limit: 12
      offset: 0
    ) {
      id
      slug
      title
      cover
      authors {
        name
      }
    }
  }
`;

async function queryLiteral(query, variables, signal) {
  const res = await fetch(LITERAL_GRAPHQL_URL, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ query, variables }),
    signal,
  });

  if (!res.ok) {
    throw new Error(`HTTP ${res.status}`);
  }

  const json = await res.json();
  if (json.errors?.length) {
    throw new Error(json.errors[0]?.message || "GraphQL error");
  }
  return json.data;
}

export default {
  components: {
    loader,
  },
  data() {
    return {
      loading: true,
      error: null,
      books: [],
      abortController: null,
    };
  },
  mounted() {
    this.fetchCurrentlyReading();
  },
  unmounted() {
    if (this.abortController) {
      this.abortController.abort();
    }
  },
  methods: {
    async fetchCurrentlyReading() {
      this.abortController = new AbortController();
      const { signal } = this.abortController;

      try {
        const profileData = await queryLiteral(
          PROFILE_QUERY,
          { handle: LITERAL_HANDLE },
          signal
        );
        const profileId = profileData?.profileByHandle?.id;
        if (!profileId) {
          throw new Error("Profile not found");
        }

        const booksData = await queryLiteral(
          BOOKS_QUERY,
          { profileId },
          signal
        );
        this.books = Array.isArray(booksData?.booksByReadingStateAndProfile)
          ? booksData.booksByReadingStateAndProfile
          : [];
      } catch (err) {
        if (err?.name === "AbortError") return;
        this.error = err?.message || "Failed to load";
      } finally {
        if (!signal.aborted) {
          this.loading = false;
        }
      }
    },
  },
};
</script>

<style scoped>
.literal-view {
  width: 100%;
  height: 100%;
  box-sizing: border-box;
  padding: 2cqmin;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
}

.status-box {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.5cqmin;
  font-size: clamp(13px, 2.5cqmin, 22px);
}

.status-text {
  margin: 0;
}

.profile-link,
.heading a {
  color: crimson;
  text-decoration: none;
}

.profile-link:hover,
.heading a:hover,
.book-card:hover .title {
  text-decoration: underline;
}

.shelf {
  width: 100%;
  margin: auto 0;
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.8cqmin;
}

.heading {
  margin: 0;
  font-size: clamp(16px, 3.2cqmin, 28px);
}

.books {
  width: 100%;
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(180px, 1fr));
  gap: 2cqmin;
  justify-items: center;
  align-items: start;
}

.books.single {
  grid-template-columns: 1fr;
}

.book-card {
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 0.8cqmin;
  color: #ffffff;
  text-decoration: none;
  max-width: 100%;
}

.cover {
  max-width: 100%;
  height: 52cqmin;
  width: auto;
  object-fit: contain;
  display: block;
}

.books.single .cover {
  height: 74cqmin;
}

.title {
  font-size: clamp(13px, 2.3cqmin, 22px);
}

.author {
  font-size: clamp(11px, 1.9cqmin, 17px);
  color: #bbbbbb;
}
</style>
