<script setup lang="ts">
import { formatCurrency, formatDate } from "~/utils/format";
import { inPeriod } from "~/utils/summaries";
import { filterExpenses, filterIncomes } from "~/utils/filters";

useSeoMeta({ title: "明細" });

const { month, setMonth } = useMonthQuery("/daily");
const {
  expenses,
  incomes,
  transfers,
  expenseCategories,
  incomeCategories,
  paymentMethods,
  recurringExpenses,
  loading,
  loadError,
  load,
} = useFinanceData({ incomeCategories: true });

const monthExpenses = computed(() => inPeriod(expenses.value, month.value));
const monthIncomes = computed(() => inPeriod(incomes.value, month.value));
const monthTransfers = computed(() => inPeriod(transfers.value, month.value).toSorted(byDate));

const tab = ref<"summary" | "details" | "income-details" | "transfer-details" | "categories">(
  "details",
);
const fillsPanel = computed(() => tab.value === "details" || tab.value === "income-details");
const tabItems = [
  { label: "支出明細", value: "details" },
  { label: "収入明細", value: "income-details" },
  { label: "振替明細", value: "transfer-details" },
  { label: "月次内訳", value: "summary" },
  { label: "カテゴリ別", value: "categories" },
];

const keyword = ref("");
const categoryId = ref("");
const paymentMethodId = ref("");
const incomeKeyword = ref("");
const incomeCategoryId = ref("");
const incomePaymentMethodId = ref("");

const categoryNames = computed(
  () => new Map(expenseCategories.value.map((item) => [item.id, item.name])),
);
const incomeCategoryNames = computed(
  () => new Map(incomeCategories.value.map((item) => [item.id, item.name])),
);
const paymentNames = computed(
  () => new Map(paymentMethods.value.map((item) => [item.id, item.name])),
);

const byDate = (a: { transaction_date: string }, b: { transaction_date: string }) =>
  a.transaction_date.localeCompare(b.transaction_date);
const ledger = computed(() =>
  filterExpenses(monthExpenses.value, {
    keyword: keyword.value,
    categoryId: categoryId.value,
    paymentMethodId: paymentMethodId.value,
  }).toSorted(byDate),
);
const incomeLedger = computed(() =>
  filterIncomes(monthIncomes.value, {
    keyword: incomeKeyword.value,
    categoryId: incomeCategoryId.value,
    paymentMethodId: incomePaymentMethodId.value,
  }).toSorted(byDate),
);

const {
  formOpen,
  editingExpense,
  editingIncome,
  exchangePreview,
  saving,
  initialDate,
  openNew,
  editExpense,
  editIncome,
  closeForm,
  save,
  deleteOpen,
  deleteDescription,
  removing,
  askDeleteExpense,
  askDeleteIncome,
  askDeleteTransfer,
  confirmDelete,
} = useTransactionEditor({ month, expenses, incomes, transfers });
const {
  transferFormOpen,
  editingTransfer,
  transferSaving,
  transferInitialDate,
  openNewTransfer,
  editTransfer,
  closeTransferForm,
  saveTransfer,
} = useTransferEditor({ month, transfers });
</script>

<template>
  <div class="flex min-w-0 flex-1">
    <UDashboardPanel class="pb-[calc(8rem+env(safe-area-inset-bottom))] sm:pb-0" id="daily">
      <template #header>
        <UDashboardNavbar
          title="明細"
          :toggle="false"
          :ui="{
            title: 'sm:sr-only',
            root: 'sm:h-auto sm:min-h-(--ui-header-height) sm:flex-wrap sm:py-2',
          }"
        >
          <template #leading>
            <AppHeaderNav />
          </template>
          <template #right>
            <MonthNavigator :model-value="month" @update:model-value="setMonth" />
            <TransferButton
              class="hidden sm:inline-flex"
              :disabled="loading || Boolean(loadError)"
              @click="openNewTransfer"
            />
            <RecordTransactionButton
              class="hidden sm:inline-flex"
              :disabled="loading || Boolean(loadError)"
              @click="openNew"
            />
            <UColorModeButton class="hidden sm:inline-flex" />
            <AppHeaderActions />
          </template>
        </UDashboardNavbar>
      </template>
      <template #body>
        <div
          class="fixed right-4 bottom-[calc(4.25rem+env(safe-area-inset-bottom))] z-20 flex justify-end gap-3 sm:hidden [&>button]:shadow-lg"
        >
          <TransferButton :disabled="loading || Boolean(loadError)" @click="openNewTransfer" />
          <RecordTransactionButton :disabled="loading || Boolean(loadError)" @click="openNew" />
        </div>
        <DataLoadState :loading="loading" :error="loadError" @retry="load">
          <UCard
            :class="fillsPanel ? 'shrink-0 sm:flex sm:flex-1 sm:flex-col' : 'shrink-0'"
            :ui="{ body: fillsPanel ? 'sm:flex sm:min-h-0 sm:flex-1 sm:flex-col' : undefined }"
          >
            <UTabs
              v-model="tab"
              orientation="horizontal"
              variant="link"
              :content="false"
              :items="tabItems"
              :ui="{
                list: 'overflow-x-auto px-0',
                indicator: 'bottom-0 h-[2px]',
                trigger: 'shrink-0 grow-0 max-sm:min-h-[44px]',
                label: 'overflow-visible text-clip whitespace-nowrap',
              }"
              class="mb-5 w-full"
            />

            <DailyCategoryTable
              v-if="tab === 'categories'"
              :month="month"
              :expenses="monthExpenses"
              :categories="expenseCategories"
            />

            <div
              v-else-if="tab === 'details'"
              class="min-w-0 sm:flex sm:min-h-0 sm:flex-1 sm:flex-col"
            >
              <h2 class="text-base font-semibold">支出明細</h2>
              <DailyLedgerFilters
                v-model:keyword="keyword"
                v-model:category-id="categoryId"
                v-model:payment-method-id="paymentMethodId"
                :categories="expenseCategories"
                :payment-methods="paymentMethods"
              />
              <DailyLedgerTable
                kind="expense"
                :items="ledger"
                :empty-text="
                  monthExpenses.length
                    ? '条件に一致する明細がありません'
                    : 'この月の支出明細はありません。'
                "
                :category-names="categoryNames"
                :payment-names="paymentNames"
                @edit="editExpense"
                @delete="askDeleteExpense"
              />
            </div>

            <div
              v-else-if="tab === 'income-details'"
              class="min-w-0 sm:flex sm:min-h-0 sm:flex-1 sm:flex-col"
            >
              <h2 class="text-base font-semibold">収入明細</h2>
              <DailyLedgerFilters
                v-model:keyword="incomeKeyword"
                v-model:category-id="incomeCategoryId"
                v-model:payment-method-id="incomePaymentMethodId"
                :categories="incomeCategories"
                :payment-methods="paymentMethods"
              />
              <DailyLedgerTable
                kind="income"
                :items="incomeLedger"
                :empty-text="
                  monthIncomes.length
                    ? '条件に一致する明細がありません'
                    : 'この月の収入明細はありません。'
                "
                :category-names="incomeCategoryNames"
                :payment-names="paymentNames"
                @edit="editIncome"
                @delete="askDeleteIncome"
              />
            </div>

            <div v-else-if="tab === 'transfer-details'" class="min-w-0">
              <h2 class="mb-4 text-base font-semibold">振替明細</h2>
              <div class="overflow-auto">
                <ul class="space-y-2 sm:hidden">
                  <li
                    v-for="item in monthTransfers"
                    :key="item.id"
                    class="rounded-md border border-default p-3"
                  >
                    <div class="flex items-start justify-between gap-3 text-sm">
                      <p class="min-w-0">{{ formatDate(item.transaction_date) }} 振替</p>
                      <p class="shrink-0 text-right tabular-nums">
                        {{ formatCurrency(item.amount) }}
                      </p>
                    </div>
                    <div class="mt-2 flex items-center justify-between gap-2">
                      <div class="min-w-0 text-xs break-words text-muted">
                        <p>
                          {{ paymentNames.get(item.from_payment_method_id) }} →
                          {{ paymentNames.get(item.to_payment_method_id) }}
                        </p>
                        <p v-if="item.description">{{ item.description }}</p>
                      </div>
                      <RowActionsMenu
                        :label="`${formatDate(item.transaction_date)} 振替`"
                        @edit="editTransfer(item)"
                        @delete="askDeleteTransfer(item)"
                      />
                    </div>
                  </li>
                </ul>
                <table class="hidden w-full min-w-[640px] text-sm sm:table">
                  <thead>
                    <tr class="border-b border-default">
                      <th class="px-3 py-2 text-left">日付</th>
                      <th class="px-3 py-2 text-left">移動</th>
                      <th class="px-3 py-2 text-right">金額</th>
                      <th class="px-3 py-2 text-left">メモ</th>
                      <th><span class="sr-only">操作</span></th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr
                      v-for="item in monthTransfers"
                      :key="item.id"
                      class="border-t border-default"
                    >
                      <td class="px-3 py-2">{{ item.transaction_date }}</td>
                      <td class="px-3 py-2">
                        {{ paymentNames.get(item.from_payment_method_id) }} →
                        {{ paymentNames.get(item.to_payment_method_id) }}
                      </td>
                      <td class="px-3 py-2 text-right tabular-nums">
                        {{ formatCurrency(item.amount) }}
                      </td>
                      <td class="px-3 py-2">{{ item.description ?? "" }}</td>
                      <td class="px-3 py-2 text-right">
                        <RowActionsMenu
                          :label="`${formatDate(item.transaction_date)} 振替`"
                          @edit="editTransfer(item)"
                          @delete="askDeleteTransfer(item)"
                        />
                      </td>
                    </tr>
                  </tbody>
                </table>
                <div v-if="!monthTransfers.length" class="py-12 text-center text-sm text-muted">
                  <p>この月の振替明細はありません。</p>
                  <UButton
                    icon="i-lucide-arrow-right-left"
                    color="neutral"
                    variant="outline"
                    class="mx-auto mt-4 flex w-fit"
                    @click="openNewTransfer"
                  >
                    振替を登録
                  </UButton>
                </div>
              </div>
            </div>

            <DailyMonthlyBreakdown
              v-else
              :month="month"
              :expenses="monthExpenses"
              :incomes="monthIncomes"
              :recurring-expenses="recurringExpenses"
              :expense-categories="expenseCategories"
              :income-categories="incomeCategories"
              :payment-methods="paymentMethods"
            />
          </UCard>
        </DataLoadState>
      </template>
    </UDashboardPanel>

    <TransactionsTransactionFormModal
      v-if="formOpen"
      v-model:open="formOpen"
      :expense-categories="expenseCategories"
      :income-categories="incomeCategories"
      :payment-methods="paymentMethods"
      :saving="saving"
      :initial-date="initialDate"
      :initial-expense="editingExpense"
      :initial-income="editingIncome"
      :exchange-preview="exchangePreview"
      :on-submit="save"
      @update:open="
        (value) => {
          if (!value) closeForm();
        }
      "
    />

    <TransactionsTransferFormModal
      v-if="transferFormOpen"
      v-model:open="transferFormOpen"
      :payment-methods="paymentMethods"
      :saving="transferSaving"
      :initial-date="transferInitialDate"
      :initial-transfer="editingTransfer"
      :on-submit="saveTransfer"
      @update:open="
        (value) => {
          if (!value) closeTransferForm();
        }
      "
    />

    <ConfirmDeleteModal
      v-model:open="deleteOpen"
      :description="deleteDescription"
      :busy="removing"
      @confirm="confirmDelete"
    />
  </div>
</template>
