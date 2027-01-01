<template>
  <div class="content">
    <div class="p-2 container">
      <!-- Reverse-alias screen -->
      <div class="m-2 p-2" v-if="!createdReverseAlias">
        <p>
          Send emails from
          <span class="font-weight-bold">{{ alias.email }}</span>
        </p>
        <small>
          To send an email from your alias to a contact, you need to create a
          <b>reverse-alias</b>, a special email address. When you send an email
          to the reverse-alias, the email will be sent from your alias to the
          contact.<br /><br />
          This Youtube video can also quickly walk you through the steps:
          <a
            href="https://www.youtube.com/watch?v=VsypF-DBaow"
            target="_blank"
            rel="noopener noreferrer"
            >How to send emails from an alias</a
          >
        </small>
        <br /><br />
        <label>
          Receiver:
          <font-awesome-icon
            v-b-tooltip.hover.top="'Where do you want to send the email?'"
            icon="question-circle"
          />
        </label>
        <b-input
          v-model="receiverEmail"
          v-on:keyup.enter="createReverseAlias"
          placeholder="First Last &lt;email@example.com&gt;"
          :disabled="loading"
        />
      </div>

      <!-- Created screen -->
      <div class="m-2 p-2" v-else>
        <p class="font-weight-bold">
          {{
            createdReverseAlias.existed
              ? "You have created this reverse-alias before:"
              : "Reverse-alias is created:"
          }}
        </p>
        <p>
          <a
            v-clipboard="() => createdReverseAlias.reverse_alias"
            v-clipboard:success="clipboardSuccessHandler"
            v-clipboard:error="clipboardErrorHandler"
            v-b-tooltip.hover
            title="Click to Copy"
            class="cursor"
          >
            <span class="text-success">
              {{ createdReverseAlias.reverse_alias }}
            </span>
          </a>
        </p>
        <small>
          You can send email from one of these mailbox(es):
          <ul style="margin-bottom: 0">
            <li v-for="mailbox in alias.mailboxes" v-bind:key="mailbox.id">
              {{ mailbox.email }}
            </li>
          </ul>
          The email will be forwarded to
          <b>{{ createdReverseAlias.contact }}</b
          >.<br />
          The receiver will see <b>{{ alias.email }}</b> as your email
          address.<br />
        </small>
      </div>

      <div class="m-2 p-2">
        <button
          class="btn btn-sm btn-primary"
          @click="createReverseAlias"
          :disabled="loading || !receiverEmail"
          v-if="!createdReverseAlias"
        >
          Create a reverse-alias
        </button>

        <button class="btn btn-sm btn-primary" @click="backToMainPage" v-else>
          <font-awesome-icon icon="arrow-left" />
          Back
        </button>
      </div>

      <!-- Reverse aliases list below create field & action buttons -->
      <div class="m-2 p-2 reverse-aliases-section">
        <div class="d-flex justify-content-between align-items-center mb-1">
          <label class="mb-0">Reverse Aliases</label>
          <button
            type="button"
            class="btn btn-link btn-sm p-0"
            :disabled="loadingReverseAliases || !alias || !alias.id"
            @click="loadReverseAliases(true)"
          >
            Refresh
          </button>
        </div>

        <div
          v-if="
            !loadingReverseAliases &&
            !reverseAliasesError &&
            reverseAliases.length > 0
          "
          class="input-group input-group-sm mb-2"
        >
          <input
            type="text"
            class="form-control"
            v-model="reverseAliasFilter"
            placeholder="Filter by contact or reverse alias..."
            aria-label="Filter reverse aliases"
          />
          <div class="input-group-append" v-if="reverseAliasFilter">
            <button
              type="button"
              class="btn btn-outline-secondary"
              @click="reverseAliasFilter = ''"
              title="Clear filter"
            >
              Clear
            </button>
          </div>
        </div>

        <div v-if="loadingReverseAliases" class="small-text text-secondary">
          Loading reverse aliases...
        </div>
        <div v-else-if="reverseAliasesError" class="small-text text-danger">
          {{ reverseAliasesError }}
        </div>
        <div
          v-else-if="reverseAliases.length === 0"
          class="small-text text-secondary"
        >
          No reverse aliases for this alias.
        </div>
        <div
          v-else-if="filteredReverseAliases.length === 0"
          class="small-text text-secondary"
        >
          No reverse aliases match "{{ reverseAliasFilter }}".
        </div>
        <ul v-else class="reverse-alias-list">
          <li
            v-for="contact in filteredReverseAliases"
            :key="contact.id"
            class="reverse-alias-item cursor"
            v-clipboard="() => getReverseAliasValue(contact)"
            v-clipboard:success="() => handleReverseAliasCopied(contact)"
            v-clipboard:error="clipboardErrorHandler"
            v-b-tooltip.hover.top="'Click to copy'"
          >
            <div class="reverse-alias-contact">
              {{ contact.contact }}
            </div>
            <div class="reverse-alias-address">
              {{ contact.reverse_alias || getReverseAliasValue(contact) }}
              <span
                v-if="copiedReverseAliasId === contact.id"
                class="badge badge-success ml-1"
                >Copied</span
              >
            </div>
          </li>
        </ul>
      </div>
    </div>
  </div>
</template>

<script>
import SLStorage from "../SLStorage";
import Navigation from "../Navigation";
import Utils from "../Utils";
import { callAPI, API_ROUTE, API_ON_ERR } from "../APIService";

export default {
  data() {
    return {
      alias: SLStorage.getTemporary("alias"),
      createdReverseAlias: null,
      loading: false,
      receiverEmail: "",
      reverseAliases: [],
      reverseAliasFilter: "",
      loadingReverseAliases: false,
      reverseAliasesLoadedForId: null,
      reverseAliasesError: "",
      copiedReverseAliasId: null,
      copyResetTimeoutId: null,
    };
  },
  computed: {
    filteredReverseAliases() {
      const query = this.reverseAliasFilter.trim().toLowerCase();
      if (!query) {
        return this.reverseAliases;
      }

      return this.reverseAliases.filter((contact) => {
        const contactEmail = (contact.contact || "").toLowerCase();
        const displayName =
          this.getReverseAliasDisplayName(contact).toLowerCase();
        const address = (contact.reverse_alias_address || "").toLowerCase();
        const reverseAlias = (contact.reverse_alias || "").toLowerCase();
        return (
          contactEmail.includes(query) ||
          displayName.includes(query) ||
          address.includes(query) ||
          reverseAlias.includes(query)
        );
      });
    },
  },
  mounted() {
    this.loadReverseAliases();
  },
  beforeDestroy() {
    if (this.copyResetTimeoutId) {
      clearTimeout(this.copyResetTimeoutId);
    }
  },
  methods: {
    clipboardSuccessHandler({ value }) {
      Utils.showSuccess(value + " copied to clipboard");
    },

    clipboardErrorHandler(err) {
      console.error("error copying reverse alias", err);
      Utils.showError("Failed to copy reverse alias");
    },

    getReverseAliasDisplayName(contact) {
      if (!contact) return "";
      if (contact.display_name || contact.name) {
        return contact.display_name || contact.name;
      }
      const raw = contact.contact || "";
      const match = raw.match(/^\s*"?([^"<]+?)"?\s*<[^>]+>\s*$/);
      return match ? match[1].trim() : "";
    },

    getReverseAliasValue(contact) {
      return contact.reverse_alias_address || contact.reverse_alias || "";
    },

    async loadReverseAliases(force = false) {
      if (!this.alias || !this.alias.id) {
        return;
      }
      if (this.loadingReverseAliases) {
        return;
      }
      if (!force && this.reverseAliasesLoadedForId === this.alias.id) {
        return;
      }

      this.loadingReverseAliases = true;
      this.reverseAliasesError = "";

      const allContacts = [];
      let pageId = 0;

      try {
        while (true) {
          const res = await callAPI(
            API_ROUTE.GET_REVERSE_ALIASES,
            {
              alias_id: this.alias.id,
              page_id: pageId,
            },
            {},
            API_ON_ERR.THROW
          );
          const contacts = (res && res.data && res.data.contacts) || [];
          if (contacts.length === 0) {
            break;
          }
          allContacts.push(...contacts);
          pageId += 1;
        }

        this.reverseAliases = allContacts;
        this.reverseAliasesLoadedForId = this.alias.id;
      } catch (err) {
        this.reverseAliasesError = "Failed to load reverse aliases.";
      } finally {
        this.loadingReverseAliases = false;
      }
    },

    handleReverseAliasCopied(contact) {
      const value = this.getReverseAliasValue(contact);
      Utils.showSuccess(value + " copied to clipboard");
      this.copiedReverseAliasId = contact.id;

      if (this.copyResetTimeoutId) {
        clearTimeout(this.copyResetTimeoutId);
      }
      this.copyResetTimeoutId = setTimeout(() => {
        this.copiedReverseAliasId = null;
      }, 1500);
    },

    async createReverseAlias() {
      this.loading = true;
      const response = await callAPI(
        API_ROUTE.CREATE_REVERSE_ALIAS,
        {
          alias_id: this.alias.id,
        },
        {
          contact: this.receiverEmail,
        },
        API_ON_ERR.TOAST
      );
      this.createdReverseAlias = response ? response.data : null;
      this.loading = false;

      if (response) {
        await this.loadReverseAliases(true);
      }
    },

    backToMainPage() {
      Navigation.navigateBack();
    },
  },
};
</script>

<style scoped>
.reverse-aliases-section {
  padding-top: 10px;
  border-top: 1px solid var(--delimiter-color);
}

.reverse-alias-list {
  list-style: none;
  padding: 0;
  margin: 0;
  max-height: 200px;
  overflow-y: auto;
}

.reverse-alias-item {
  padding: 5px 6px;
  border-radius: 4px;
}

.reverse-alias-item:hover {
  background-color: var(--delete-button-hover-color);
}

.reverse-alias-contact {
  font-size: 12px;
  font-weight: 500;
}

.reverse-alias-address {
  font-size: 11px;
  opacity: 0.85;
  word-break: break-all;
}
</style>
