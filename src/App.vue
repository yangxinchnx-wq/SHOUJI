<script setup lang="ts">
import { onMounted } from 'vue-lynx'

import './App.css'
import lynxLogo from './assets/lynx-logo.png'

onMounted(() => {
  console.info('Hello, Vue Lynx — Redmi K100 viewport (465 x 1008)')
})
</script>

<template>
  <view class="Viewport">
    <view class="Screen">
      <view class="Glow" />

      <view class="Hero">
        <view class="LogoRing">
          <image :src="lynxLogo" class="LogoImg" />
        </view>
        <text class="Title">Vue Lynx App</text>
        <text class="Subtitle">跨端初始页 · 为 K100 打造</text>
      </view>

      <view class="Card">
        <view class="CardRow">
          <text class="CardKey">机型</text>
          <text class="CardVal">Redmi K100 · 6.83" AMOLED</text>
        </view>
        <view class="Divider" />
        <view class="CardRow">
          <text class="CardKey">物理分辨率</text>
          <text class="CardVal">2772 × 1280 · 1.5K</text>
        </view>
        <view class="Divider" />
        <view class="CardRow">
          <text class="CardKey">屏幕比例</text>
          <text class="CardVal">19.5 : 9</text>
        </view>
        <view class="Divider" />
        <view class="CardRow">
          <text class="CardKey">设计视口</text>
          <text class="CardVal">465 × 1008 px</text>
        </view>
        <view class="Divider" />
        <view class="CardRow">
          <text class="CardKey">刷新率</text>
          <text class="CardVal">165 Hz 电竞直屏</text>
        </view>
      </view>

      <view class="Footer">
        <view class="ProgressTrack">
          <view class="ProgressFill" />
        </view>
        <text class="LoadingText">Loading on Lynx engine…</text>
      </view>
    </view>
  </view>
</template>
