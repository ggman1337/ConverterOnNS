<script lang="ts" setup>
import { $navigateTo } from 'nativescript-vue';
import LengthConverter from './LengthConverter.vue';
import WeightConverter from './WeightConverter.vue';
import AreaConverter from './AreaConverter.vue';
import CurrencyConverter from './CurrencyConverter.vue';
import TemperatureConverter from './TemperatureConverter.vue';

interface Category {
  id: string;
  name: string;
  component: any;
}

const categories: Category[] = [
  { id: 'length', name: 'Длина', component: LengthConverter},
  { id: 'weight', name: 'Вес', component: WeightConverter},
  { id: 'area', name: 'Площадь', component: AreaConverter},
  { id: 'currency', name: 'Валюта', component: CurrencyConverter},
  { id: 'temp', name: 'Температура', component: TemperatureConverter},
];

function navigateToConverter(component: any) {
  $navigateTo(component);
}
</script>

<template>
  <Frame>
    <Page>
      <ActionBar>
        <Label text="Конвертер" class="action-bar-title-home" />
      </ActionBar>
      <ScrollView>
        <StackLayout class="page-content-home">
          <Label text="Выберите тип конвертации:" class="title-label" />

          <GridLayout rows="auto" columns="*, *" height="70" marginBottom="10">
            <StackLayout col="0" class="card-content" @tap="navigateToConverter(categories[0].component)">
              <Label :text="categories[0].name" class="card-name" />
            </StackLayout>
            
            <StackLayout col="1" class="card-content" @tap="navigateToConverter(categories[1].component)">
              <Label :text="categories[1].name" class="card-name" />
            </StackLayout>
          </GridLayout>
          
          <GridLayout rows="auto" columns="*, *" height="70" marginBottom="10">
            <StackLayout col="0" class="card-content" @tap="navigateToConverter(categories[2].component)">
              <Label :text="categories[2].name" class="card-name" />
            </StackLayout>
            
            <StackLayout col="1" class="card-content" @tap="navigateToConverter(categories[3].component)">
              <Label :text="categories[3].name" class="card-name" />
            </StackLayout>
          </GridLayout>
          
          <StackLayout class="card-content" height="70" @tap="navigateToConverter(categories[4].component)">
            <Label :text="categories[4].name" class="card-name" />
          </StackLayout>
        </StackLayout>
      </ScrollView>
    </Page>
  </Frame>
</template>
