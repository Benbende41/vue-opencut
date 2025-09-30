# Vue OpenCut 快速启动指南

## 项目初始化

```bash
# 1. 创建Vue项目
npm create vue@latest vue-opencut
cd vue-opencut

# 2. 安装核心依赖
npm install pinia @vueuse/core
npm install @ffmpeg/ffmpeg @ffmpeg/core @ffmpeg/util
npm install tailwindcss @tailwindcss/typography
npm install naive-ui

# 3. 安装开发依赖
npm install -D @types/node
```

## 项目结构

```
src/
├── components/
│   ├── editor/
│   │   ├── Timeline/
│   │   │   ├── Timeline.vue
│   │   │   ├── TimelineTrack.vue
│   │   │   ├── TimelineElement.vue
│   │   │   └── TimelineRuler.vue
│   │   ├── PreviewPanel.vue
│   │   └── MediaPanel.vue
│   └── ui/
├── stores/
│   ├── timeline.ts
│   ├── media.ts
│   └── playback.ts
├── composables/
│   ├── useTimeline.ts
│   ├── useMediaProcessing.ts
│   └── useDragDrop.ts
├── lib/
│   ├── media-processing.ts
│   └── timeline-utils.ts
└── types/
    ├── timeline.ts
    └── media.ts
```

## 第一步：创建基础时间轴

### 1. 定义类型 (types/timeline.ts)

```typescript
export interface TimelineElement {
  id: string
  type: 'video' | 'audio' | 'text'
  startTime: number
  duration: number
  name: string
}

export interface TimelineTrack {
  id: string
  type: 'video' | 'audio' | 'text'
  elements: TimelineElement[]
  muted: boolean
}
```

### 2. 创建Pinia Store (stores/timeline.ts)

```typescript
import { defineStore } from 'pinia'
import { ref, computed } from 'vue'
import type { TimelineTrack, TimelineElement } from '@/types/timeline'

export const useTimelineStore = defineStore('timeline', () => {
  const tracks = ref<TimelineTrack[]>([])
  const selectedElements = ref<string[]>([])
  const currentTime = ref(0)
  const zoomLevel = ref(1)

  const totalDuration = computed(() => {
    let maxDuration = 0
    tracks.value.forEach(track => {
      track.elements.forEach(element => {
        const endTime = element.startTime + element.duration
        if (endTime > maxDuration) {
          maxDuration = endTime
        }
      })
    })
    return maxDuration
  })

  const addTrack = (type: TimelineTrack['type']) => {
    const newTrack: TimelineTrack = {
      id: `track-${Date.now()}`,
      type,
      elements: [],
      muted: false
    }
    tracks.value.push(newTrack)
    return newTrack.id
  }

  const addElement = (trackId: string, element: Omit<TimelineElement, 'id'>) => {
    const track = tracks.value.find(t => t.id === trackId)
    if (track) {
      const newElement: TimelineElement = {
        ...element,
        id: `element-${Date.now()}`
      }
      track.elements.push(newElement)
    }
  }

  return {
    tracks,
    selectedElements,
    currentTime,
    zoomLevel,
    totalDuration,
    addTrack,
    addElement
  }
})
```

### 3. 创建时间轴组件 (components/editor/Timeline/Timeline.vue)

```vue
<template>
  <div class="timeline-container bg-gray-900 text-white">
    <!-- 时间轴标尺 -->
    <div class="timeline-ruler bg-gray-800 h-8 flex items-center px-4">
      <div 
        v-for="second in Math.ceil(totalDuration)" 
        :key="second"
        class="text-xs text-gray-400"
        :style="{ marginRight: `${60 * zoomLevel}px` }"
      >
        {{ formatTime(second) }}
      </div>
    </div>

    <!-- 轨道区域 -->
    <div class="tracks-container">
      <TimelineTrack
        v-for="track in tracks"
        :key="track.id"
        :track="track"
        :zoom-level="zoomLevel"
        @element-click="handleElementClick"
      />
    </div>

    <!-- 添加轨道按钮 -->
    <div class="p-4">
      <n-button @click="addVideoTrack" class="mr-2">添加视频轨道</n-button>
      <n-button @click="addAudioTrack">添加音频轨道</n-button>
    </div>
  </div>
</template>

<script setup lang="ts">
import { computed } from 'vue'
import { useTimelineStore } from '@/stores/timeline'
import TimelineTrack from './TimelineTrack.vue'

const timelineStore = useTimelineStore()

const tracks = computed(() => timelineStore.tracks)
const totalDuration = computed(() => timelineStore.totalDuration)
const zoomLevel = computed(() => timelineStore.zoomLevel)

const addVideoTrack = () => {
  timelineStore.addTrack('video')
}

const addAudioTrack = () => {
  timelineStore.addTrack('audio')
}

const handleElementClick = (elementId: string) => {
  console.log('Element clicked:', elementId)
}

const formatTime = (seconds: number) => {
  const mins = Math.floor(seconds / 60)
  const secs = seconds % 60
  return `${mins}:${secs.toString().padStart(2, '0')}`
}
</script>
```

## 学习资源推荐

### 必学技术点

1. **Canvas API**
   - [MDN Canvas教程](https://developer.mozilla.org/zh-CN/docs/Web/API/Canvas_API/Tutorial)
   - [Canvas实战案例](https://github.com/airingursb/canvas)

2. **FFmpeg.js**
   - [官方文档](https://github.com/ffmpegwasm/ffmpeg.wasm)
   - [视频处理示例](https://ffmpegwasm.netlify.app/)

3. **拖拽交互**
   - [Vue Draggable](https://github.com/SortableJS/vue.draggable.next)
   - [VueUse useDraggable](https://vueuse.org/core/useDraggable/)

4. **Web Audio API**
   - [Web Audio API指南](https://developer.mozilla.org/zh-CN/docs/Web/API/Web_Audio_API)

### 实践建议

1. **先实现静态UI**：使用你熟悉的Naive UI快速搭建界面
2. **逐步添加交互**：从简单的点击、拖拽开始
3. **集成媒体处理**：最后添加视频处理功能
4. **参考原项目**：遇到问题时查看OpenCut的实现

## 下一步计划

1. **Week 1**: 完成基础时间轴UI
2. **Week 2**: 实现拖拽和基础交互
3. **Week 3**: 学习并集成FFmpeg.js
4. **Week 4**: 添加视频预览功能
5. **Week 5-6**: 完善功能和优化性能

开始吧！先把基础架构搭建起来，然后逐步添加功能。