<script lang="ts" setup>
import { ref, computed } from 'nativescript-vue';

interface UnitDef {
  toBase: (v: number) => number;
  fromBase: (v: number) => number;
}

const inputValue = ref('');
const fromIndex = ref(0);
const toIndex = ref(1);

const units = ['°C', '°F', 'K'];

const converters: Record<string, UnitDef> = {
  '°C': {
    toBase: (v) => v,
    fromBase: (v) => v,
  },
  '°F': {
    toBase: (v) => (v - 32) * 5 / 9,
    fromBase: (v) => v * 9 / 5 + 32,
  },
  'K': {
    toBase: (v) => v - 273.15,
    fromBase: (v) => v + 273.15,
  },
};

const result = computed(() => {
  const valStr = inputValue.value.trim();
  if (!valStr || Number.isNaN(Number(valStr))) return 'Введите число';
  const v = Number(valStr);
  const fromUnit = units[fromIndex.value];
  const toUnit = units[toIndex.value];
  const fromDef = converters[fromUnit];
  const toDef = converters[toUnit];

  const base = fromDef.toBase!(v);
  const out = toDef.fromBase!(base);
  return out.toFixed(2);
});

function append(digit: string) {
  if (digit === '⌫') {
    inputValue.value = inputValue.value.slice(0, -1);
    return;
  }
  if (digit === 'C') {
    inputValue.value = '';
    return;
  }
  if (digit === '.' && inputValue.value.includes('.')) return;
  inputValue.value += digit;
}

function clearInput() {
  inputValue.value = '';
}

function backspace() {
  inputValue.value = inputValue.value.slice(0, -1);
}

function swapUnits() {
  [fromIndex.value, toIndex.value] = [toIndex.value, fromIndex.value];
}

function setFromUnit(index: number) {
  fromIndex.value = index;
}

function setToUnit(index: number) {
  toIndex.value = index;
}
</script>

<template>
  <Page>
    <ActionBar>
      <Label text="Конвертер температуры" class="action-bar-title" />
      <NavigationButton @tap="$navigateBack"/>
    </ActionBar>
    <ScrollView>
      <StackLayout class="page-content">
        <StackLayout class="section">
          <Label text="Из этого:" class="section-label" />
          <WrapLayout orientation="horizontal" class="unit-buttons">
            <Button
              v-for="(unit, idx) in units"
              :key="idx"
              :text="unit"
              @tap="setFromUnit(idx)"
              :class="fromIndex === idx ? 'unit-button unit-button-active' : 'unit-button'"
            />
          </WrapLayout>
          <Label
            :text="inputValue || '0'"
            class="input-display"
          />
        </StackLayout>

        <Button
          text="ПОМЕНЯТЬ"
          @tap="swapUnits"
          class="swap-button"
        />

        <StackLayout class="section">
          <Label text="В это:" class="section-label" />
          <WrapLayout orientation="horizontal" class="unit-buttons">
            <Button
              v-for="(unit, idx) in units"
              :key="idx"
              :text="unit"
              @tap="setToUnit(idx)"
              :class="toIndex === idx ? 'unit-button unit-button-active' : 'unit-button'"
            />
          </WrapLayout>
          <Label
            :text="result"
            class="result-display"
          />
        </StackLayout>
        <StackLayout class="divider" />

        <Label text="Введите число:" class="keypad-label" />

        <StackLayout class="keypad-container">
          <WrapLayout orientation="horizontal" class="keypad-row">
            <Button text="1" @tap="append('1')" class="keypad-button" width="33%" />
            <Button text="2" @tap="append('2')" class="keypad-button" width="33%" />
            <Button text="3" @tap="append('3')" class="keypad-button" width="33%" />
          </WrapLayout>
          
          <WrapLayout orientation="horizontal" class="keypad-row">
            <Button text="4" @tap="append('4')" class="keypad-button" width="33%" />
            <Button text="5" @tap="append('5')" class="keypad-button" width="33%" />
            <Button text="6" @tap="append('6')" class="keypad-button" width="33%" />
          </WrapLayout>
          
          <WrapLayout orientation="horizontal" class="keypad-row">
            <Button text="7" @tap="append('7')" class="keypad-button" width="33%" />
            <Button text="8" @tap="append('8')" class="keypad-button" width="33%" />
            <Button text="9" @tap="append('9')" class="keypad-button" width="33%" />
          </WrapLayout>
          
          <WrapLayout orientation="horizontal" class="keypad-row">
            <Button text="." @tap="append('.')" class="keypad-button keypad-button-secondary" width="33%" />
            <Button text="0" @tap="append('0')" class="keypad-button" width="33%" />
            <Button text="⌫" @tap="backspace" class="keypad-button keypad-button-backspace" width="33%" />
          </WrapLayout>
        </StackLayout>

        <Button text="C" @tap="clearInput" class="clear-button" />
        <Button text="Вернуться назад" @tap="$navigateBack" class="back-button"/>
      </StackLayout>
    </ScrollView>
  </Page>
</template>
