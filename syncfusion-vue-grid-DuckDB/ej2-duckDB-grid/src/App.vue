<script setup lang="ts">
import { onMounted, ref } from 'vue';
import {
  ColumnDirective,
  ColumnsDirective,
  DataSourceChangedEventArgs,
  DataStateChangeEventArgs,
  Edit,
  Filter,
  Grid,
  GridComponent,
  Page,
  Search,
  Sort,
  Toolbar
} from '@syncfusion/ej2-vue-grids';
import {
  addRetailRecord,
  deleteRetailRecord,
  getRetailSalesData,
  saveRetailBatchChanges,
  updateRetailRecord,
  type GridFilter,
  type GridSearch,
  type GridSort,
  type RetailBatchChanges,
  type RetailRecord
} from './duckdb';

type RetailGridData = {
  result: Record<string, unknown>[];
  count: number;
  revision: number;
};

type RetailDataSourceChangedEvent = Omit<
  DataSourceChangedEventArgs,
  'changes' | 'data' | 'endEdit' | 'cancelEdit'
> & {
  action?: string;
  changes?: RetailBatchChanges;
  promise?: Promise<unknown>;
  state?: DataStateChangeEventArgs;
  data?: RetailRecord | RetailRecord[];
  endEdit?: () => void;
  cancelEdit?: () => void;
};

Grid.Inject(Page, Sort, Filter, Toolbar, Edit, Search);

const gridData = ref<RetailGridData>({
  result: [],
  count: 0,
  revision: 0
});
let dataRevision = 0;
let pendingBatchSave: Promise<void> | null = null;

const loadData = async (
  skip = 0,
  take = 20,
  sorted: GridSort[] = [],
  filters: GridFilter[] = [],
  searches: GridSearch[] = []
): Promise<void> => {
  const data = await getRetailSalesData({
    skip,
    take,
    sorted,
    filters,
    searches
  });

  gridData.value = { ...data, revision: ++dataRevision };
};

onMounted(() => {
  void loadData(0, 20).catch((error: unknown) => {
    console.error('DuckDB query failed:', error);
  });
});

const handleDataStateChange = (state: DataStateChangeEventArgs): void => {
  void loadData(
    state.skip ?? 0,
    state.take ?? 20,
    (state.sorted ?? []) as GridSort[],
    (state.where ?? []) as GridFilter[],
    (state.search ?? []) as GridSearch[]
  ).catch((error: unknown) => {
    console.error('DuckDB query failed:', error);
  });
};

const handleDataSourceChanged = (event: DataSourceChangedEventArgs): void => {
  const state = event as RetailDataSourceChangedEvent;

  if (state.requestType === 'batchsave') {
    if (state.changes) {
      const savePromise = saveRetailBatchChanges(state.changes);
      pendingBatchSave = savePromise;

      void savePromise
        .then(() => state.endEdit?.())
        .catch((error: unknown) => {
          console.error('DuckDB batch save failed:', error);
          state.cancelEdit?.();
        })
        .finally(() => {
          if (pendingBatchSave === savePromise) {
            pendingBatchSave = null;
          }
        });

      return;
    }

    if (!state.promise || !state.state) {
      console.error('Batch refresh did not provide a query state.');
      state.cancelEdit?.();
      return;
    }

    void (async () => {
      try {
        await pendingBatchSave;
        await loadData(
          state.state?.skip ?? 0,
          state.state?.take ?? 20,
          (state.state?.sorted ?? []) as GridSort[],
          (state.state?.where ?? []) as GridFilter[],
          (state.state?.search ?? []) as GridSearch[]
        );
        state.endEdit?.();
      } catch (error) {
        console.error('DuckDB batch refresh failed:', error);
        state.cancelEdit?.();
      }
    })();
    return;
  }

  if (state.requestType === 'save' && state.action === 'add') {
    void (async () => {
      try {
        const record = state.data as RetailRecord;
        await addRetailRecord({
          ...record,
          TotalAmount: Number(record.Quantity) * Number(record.UnitPrice)
        });
        state.endEdit?.();
      } catch (error) {
        console.error('DuckDB Add Failed:', error);
        state.cancelEdit?.();
      }
    })();
    return;
  }

  if (state.requestType === 'delete') {
    void (async () => {
      try {
        const records = Array.isArray(state.data)
          ? state.data
          : [state.data as RetailRecord];
        await Promise.all(records.map(record =>
          deleteRetailRecord(Number(record.TransactionID))
        ));
        state.endEdit?.();
      } catch (error) {
        console.error('DuckDB Delete Failed:', error);
        state.cancelEdit?.();
      }
    })();
    return;
  }

  if (state.requestType === 'save' && state.action === 'edit') {
    void (async () => {
      try {
        await updateRetailRecord(state.data as RetailRecord);
        state.endEdit?.();
      } catch (error) {
        console.error('DuckDB update failed:', error);
        state.cancelEdit?.();
      }
    })();
  }
};

const toolbarItems = ['Add', 'Edit', 'Delete', 'Update', 'Cancel', 'Search'];
const editSettings = {
  allowAdding: true,
  allowEditing: true,
  allowDeleting: true,
  mode: 'Batch'
};
const pageSettings = { pageSize: 20 };
</script>

<template>
  <div class="grid-page">
    <GridComponent
      :dataSource="gridData"
      :allowPaging="true"
      :allowSorting="true"
      :allowFiltering="true"
      :editSettings="editSettings"
      :toolbar="toolbarItems"
      :pageSettings="pageSettings"
      @dataStateChange="handleDataStateChange"
      @dataSourceChanged="handleDataSourceChanged"
      :height="450"
    >
      <ColumnsDirective>
        <ColumnDirective
          field="TransactionID"
          headerText="Transaction ID"
          width="130"
          type="number"
          textAlign="Right"
          :isPrimaryKey="true"
          :validationRules="{ required: true, number: true, min: 1 }"
        />
        <ColumnDirective
          field="CustomerName"
          headerText="Customer Name"
          width="140"
          :validationRules="{ required: true }"
        />
        <ColumnDirective
          field="OrderDate"
          headerText="Order Date"
          format="yyyy-MM-dd"
          editType="datepickeredit"
          type="date"
          width="140"
          :validationRules="{ required: true }"
        />
        <ColumnDirective
          field="Country"
          headerText="Country"
          width="120"
          :validationRules="{ required: true }"
        />
        <ColumnDirective
          field="ProductName"
          headerText="Product"
          width="140"
          :validationRules="{ required: true }"
        />
        <ColumnDirective field="Category" headerText="Category" width="140" />
        <ColumnDirective
          field="Quantity"
          headerText="Quantity"
          width="90"
          type="number"
          textAlign="Right"
          editType="numericedit"
        />
        <ColumnDirective
          field="UnitPrice"
          headerText="Unit Price"
          width="120"
          textAlign="Right"
          format="C2"
          editType="numericedit"
        />
        <ColumnDirective
          field="TotalAmount"
          headerText="Total Amount"
          width="140"
          textAlign="Right"
          format="C2"
          editType="numericedit"
          :validationRules="{ required: true, number: true, min: 0 }"
        />
        <ColumnDirective
          field="PaymentMethod"
          headerText="Payment Method"
          width="140"
          :validationRules="{ required: true }"
        />
        <ColumnDirective field="OrderStatus" headerText="Status" width="120" />
      </ColumnsDirective>
    </GridComponent>
  </div>
</template>

<style>
@import '@syncfusion/ej2-material3-theme/styles/grid/index.css';

html,
body,
#app {
  min-height: 100%;
  margin: 0;
}

#app {
  width: auto;
  max-width: none;
  min-height: 100vh;
  display: block;
  text-align: left;
  border: 0;
}

.grid-page {
  padding: 20px;
}
</style>
