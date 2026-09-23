<script setup lang="ts">
import { computed, ref, watch, onMounted, onUnmounted } from "vue";
import { Icon, buildIcon, getIcon, loadIcons } from "@iconify/vue";
import type { MediaFile } from "@/types/file-system";
import MediaCard from "./MediaCard.vue";
import { useVirtualList, useElementSize } from "@vueuse/core";

// GLightbox imports
import GLightbox from "glightbox";
import "glightbox/dist/css/glightbox.min.css";
import type { GLightboxInstance } from "glightbox";
import { globalSyncWarning } from "@/composables/useGlobalState";

const props = defineProps<{
  files: MediaFile[];
  gridSize: number;
}>();

// Lightbox state
let lgInstance: GLightboxInstance | null = null;
let currentActiveIndex = -1;

// Registry of dynamically created Object URLs
const objectUrls = new Map<number, string>();

// Global click listener for delegating events like copy filename
let globalClickListener: ((e: MouseEvent) => void) | null = null;

// Custom zoom state
let currentScale = 1;
const zoomStep = 0.15;
const maxScale = 5;
const minScale = 0.1;

let wheelListener: ((e: WheelEvent) => void) | null = null;

// A transparent 1x1 base64 GIF as placeholder
const transparentGif =
  "data:image/gif;base64,R0lGODlhAQABAIAAAAAAAP///yH5BAEAAAAALAAAAAABAAEAAAIBRAA7";

// Helper functions for metadata
const formatBytes = (bytes: number, decimals = 2) => {
  if (!+bytes) {
    return "0 Bytes";
  }
  const k = 1024;
  const dm = decimals < 0 ? 0 : decimals;
  const sizes = ["Bytes", "KB", "MB", "GB", "TB", "PB", "EB", "ZB", "YB"];
  const i = Math.floor(Math.log(bytes) / Math.log(k));
  return `${parseFloat((bytes / Math.pow(k, i)).toFixed(dm))} ${sizes[i]}`;
};

const formatDate = (timestamp: number) => {
  const d = new Date(timestamp);
  return d.toLocaleString();
};

// Icons used by the lightbox info panel. They are injected as raw SVG markup,
// so the icon data is preloaded and rendered through the Iconify builder.
const COPY_ICONS = {
  fileName: "heroicons-outline:document-duplicate",
  filePath: "heroicons-outline:clipboard-copy",
  copied: "heroicons-outline:check",
} as const;

let copyIconsPromise: Promise<void> | null = null;

const ensureCopyIcons = () => {
  copyIconsPromise ??= new Promise<void>((resolve) => {
    // Never let a slow icon request delay opening the lightbox; the buttons
    // fall back to a text label and pick up the icons on the next open.
    const timeoutId = setTimeout(resolve, 1500);
    loadIcons(Object.values(COPY_ICONS), () => {
      clearTimeout(timeoutId);
      resolve();
    });
  });
  return copyIconsPromise;
};

const HTML_ENTITIES: Record<string, string> = {
  "&": "&amp;",
  "<": "&lt;",
  ">": "&gt;",
  '"': "&quot;",
  "'": "&#39;",
};

const escapeHtml = (value: string) =>
  value.replace(/[&<>"']/g, (char) => HTML_ENTITIES[char] ?? char);

const buildIconHtml = (name: string, size = 14, fallback = "") => {
  const iconData = getIcon(name);
  if (!iconData) {
    return fallback ? `<span class="text-xs">${escapeHtml(fallback)}</span>` : "";
  }
  const { attributes, body } = buildIcon(iconData, { width: size, height: size });
  const attrs = Object.entries(attributes)
    .map(([key, value]) => `${key}="${String(value)}"`)
    .join(" ");
  return `<svg ${attrs}>${body}</svg>`;
};

const copyButtonClass =
  "shrink-0 p-1 rounded cursor-pointer hover:bg-black/10 transition-colors leading-none";

const buildMetaHtml = (resolution: string, size: string, date: string) => `
            <div class="whitespace-nowrap">分辨率: ${resolution}</div>
            <div class="whitespace-nowrap">大小: ${size}</div>
            <div class="whitespace-nowrap">日期: ${date}</div>
          `;

// GLightbox rewrites the whole description when the mobile "See more" link is
// expanded, so the rendered metadata row is cached to be restored afterwards.
const slideMetaCache = new Map<number, string>();

const buildMediaInfoHtml = (file: MediaFile) => {
  // The File System Access API never exposes the absolute OS path, so the
  // root-relative virtual path is the most complete path we can show.
  const fullPath = file.id;
  const fileNameIcon = buildIconHtml(COPY_ICONS.fileName, 14, "复制");
  const filePathIcon = buildIconHtml(COPY_ICONS.filePath, 14, "复制");

  return `<div class="text-left flex flex-col gap-1 text-sm leading-tight">
    <div class="flex items-start gap-2">
      <span class="open-media-link cursor-pointer hover:underline font-medium break-all">${escapeHtml(file.name)}</span>
      <button type="button" data-copy-target="name" class="${copyButtonClass}" title="复制文件名">${fileNameIcon}</button>
    </div>
    <div class="flex items-start gap-2 text-xs opacity-90">
      <span data-copy-target="path" class="cursor-pointer hover:underline break-all" title="复制完整路径">${escapeHtml(fullPath)}</span>
      <button type="button" data-copy-target="path" class="${copyButtonClass}" title="复制完整路径">${filePathIcon}</button>
    </div>
    <div class="media-meta flex flex-wrap items-center gap-x-5 gap-y-1 text-xs opacity-90 leading-tight">
      <div class="whitespace-nowrap">加载中...</div>
    </div>
  </div>`;
};

const copyText = async (text: string) => {
  try {
    await navigator.clipboard.writeText(text);
    return true;
  } catch (err) {
    console.error("Failed to copy text: ", err);
    return false;
  }
};

const showCopiedState = (button: HTMLElement) => {
  if (!button.hasAttribute("data-original-html")) {
    button.setAttribute("data-original-html", button.innerHTML);
  }
  button.innerHTML = buildIconHtml(COPY_ICONS.copied, 14, "已复制");
  setTimeout(() => {
    if (document.body.contains(button)) {
      button.innerHTML = button.getAttribute("data-original-html") || "";
      button.removeAttribute("data-original-html");
    }
  }, 2000);
};

const getObjectUrlForFile = async (index: number) => {
  const existingUrl = objectUrls.get(index);
  if (existingUrl) {
    return existingUrl;
  }

  const fileItem = props.files[index];
  if (!fileItem) {
    return null;
  }

  const file = await fileItem.handle.getFile();
  const objectUrl = URL.createObjectURL(file);
  objectUrls.set(index, objectUrl);
  return objectUrl;
};

const openLightbox = async (index: number) => {
  if (!lgInstance) {
    return;
  }
  // Make sure the copy icons are cached before the slide markup is generated
  await ensureCopyIcons();
  currentActiveIndex = index;
  lgInstance.setElements(lightboxSources.value);
  lgInstance.openAt(index);
};

const updateZoom = () => {
  const currentSlide = document.querySelector(".gslide.current");
  if (!currentSlide) {
    return;
  }
  const img = currentSlide.querySelector(".gslide-media img") as HTMLElement;
  if (img) {
    img.style.transform = `scale(${currentScale})`;
    img.style.transition = "transform 0.15s ease-out";
  }
};

const updateZoomControlsVisibility = () => {
  const wrapper = document.getElementById("zoom-controls-wrapper");
  if (!wrapper) {
    return;
  }
  const isVideo = props.files[currentActiveIndex]?.type === "video";
  wrapper.style.display = isVideo ? "none" : "flex";
};

const setupCustomZoom = () => {
  const container = document.getElementById("glightbox-body");
  if (!container) {
    return;
  }

  // Add zoom buttons if they don't exist
  let toolbar = container.querySelector(".gslide-description");
  if (!toolbar) {
    toolbar = container.querySelector(".ginner-container");
  }

  if (toolbar && !document.getElementById("custom-zoom-controls")) {
    const controls = document.createElement("div");
    controls.id = "custom-zoom-controls";
    controls.className =
      "absolute bottom-4 right-4 flex gap-2 bg-black/50 p-2 rounded-lg text-white pointer-events-auto items-center";
    controls.style.zIndex = "99999";
    controls.innerHTML = `
      <button id="download-btn" class="p-2 hover:bg-white/20 rounded cursor-pointer" title="下载当前媒体文件">
        <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path><polyline points="7 10 12 15 17 10"></polyline><line x1="12" y1="15" x2="12" y2="3"></line></svg>
      </button>
      <div id="zoom-controls-wrapper" class="flex items-center gap-2">
        <div class="w-px h-5 bg-white/30 mx-1"></div>
        <button id="zoom-out-btn" class="p-2 hover:bg-white/20 rounded cursor-pointer" title="缩小 (Mouse Wheel Down)">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line><line x1="8" y1="11" x2="14" y2="11"></line></svg>
        </button>
        <div id="zoom-level-display" class="flex items-center justify-center w-12 text-sm font-medium">100%</div>
        <button id="zoom-in-btn" class="p-2 hover:bg-white/20 rounded cursor-pointer" title="放大 (Mouse Wheel Up)">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="11" cy="11" r="8"></circle><line x1="21" y1="21" x2="16.65" y2="16.65"></line><line x1="11" y1="8" x2="11" y2="14"></line><line x1="8" y1="11" x2="14" y2="11"></line></svg>
        </button>
        <button id="zoom-reset-btn" class="p-2 hover:bg-white/20 rounded cursor-pointer" title="重置">
          <svg xmlns="http://www.w3.org/2000/svg" width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path><path d="M3 3v5h5"></path></svg>
        </button>
      </div>
    `;
    container.appendChild(controls);

    const updateDisplay = () => {
      const display = document.getElementById("zoom-level-display");
      if (display) {
        display.textContent = `${Math.round(currentScale * 100)}%`;
      }
      updateZoom();
    };

    document.getElementById("zoom-in-btn")?.addEventListener("click", (e) => {
      e.stopPropagation();
      if (currentScale < maxScale) {
        currentScale += zoomStep;
        updateDisplay();
      }
    });

    document.getElementById("zoom-out-btn")?.addEventListener("click", (e) => {
      e.stopPropagation();
      if (currentScale > minScale) {
        currentScale -= zoomStep;
        updateDisplay();
      }
    });

    document.getElementById("zoom-reset-btn")?.addEventListener("click", (e) => {
      e.stopPropagation();
      currentScale = 1;
      updateDisplay();
    });

    document.getElementById("download-btn")?.addEventListener("click", async (e) => {
      e.stopPropagation();
      if (currentActiveIndex === -1 || !props.files[currentActiveIndex]) {
        return;
      }

      const fileItem = props.files[currentActiveIndex];
      if (!fileItem) {
        return;
      }

      const btn = e.currentTarget as HTMLButtonElement;

      try {
        btn.style.opacity = "0.5";
        btn.style.pointerEvents = "none";

        let url = objectUrls.get(currentActiveIndex);
        let createdUrl = false;

        if (!url) {
          const file = await fileItem.handle.getFile();
          url = URL.createObjectURL(file);
          createdUrl = true;
        }

        const a = document.createElement("a");
        a.href = url;
        a.download = fileItem.name;
        document.body.appendChild(a);
        a.click();
        document.body.removeChild(a);

        if (createdUrl) {
          URL.revokeObjectURL(url);
        }
      } catch (err: any) {
        console.error("Download failed:", err);
        if (err.name === "NotFoundError" || err.name === "NotAllowedError") {
          globalSyncWarning.value = true;
        }
      } finally {
        btn.style.opacity = "1";
        btn.style.pointerEvents = "auto";
      }
    });
  }

  updateZoomControlsVisibility();

  const updateDisplay = () => {
    const display = document.getElementById("zoom-level-display");
    if (display) {
      display.textContent = `${Math.round(currentScale * 100)}%`;
    }
    updateZoom();
  };

  if (!wheelListener) {
    wheelListener = (e: WheelEvent) => {
      const isLightboxOpen = document.body.classList.contains("glightbox-open");
      if (!isLightboxOpen) {
        return;
      }

      const currentSlide = document.querySelector(".gslide.current");
      if (!currentSlide) {
        return;
      }

      const mediaNode = currentSlide.querySelector(".gslide-media img");
      if (!mediaNode) {
        return;
      } // Only zoom images

      e.preventDefault();

      if (e.deltaY < 0) {
        if (currentScale < maxScale) {
          currentScale += zoomStep;
        }
      } else {
        if (currentScale > minScale) {
          currentScale -= zoomStep;
        }
        // ensure exact 1.0 is easily reached
        if (Math.abs(currentScale - 1) < zoomStep) {
          // snap to 1 if close
          if (currentScale > 1 && e.deltaY > 0) {
            currentScale = 1;
          }
          if (currentScale < 1 && e.deltaY < 0) {
            currentScale = 1;
          }
        }
      }

      updateDisplay();
    };
    window.addEventListener("wheel", wheelListener, { passive: false });
  }
};

// Map files to GLightbox dynamic source format
const lightboxSources = computed(() => {
  return props.files.map((file) => {
    // We use a transparent placeholder initially, and load the real file lazily
    return {
      href: file.type === "image" ? transparentGif : "",
      type: file.type === "image" ? "image" : "video",
      title: "",
      description: buildMediaInfoHtml(file),
      videoProvider: file.type === "video" ? "local" : undefined,
    };
  });
});

onMounted(() => {
  globalClickListener = async (e: MouseEvent) => {
    const target = e.target as HTMLElement;
    const openLink = target.closest(".open-media-link");
    if (openLink) {
      e.stopPropagation();

      try {
        const objectUrl = await getObjectUrlForFile(currentActiveIndex);
        if (objectUrl) {
          window.open(objectUrl, "_blank");
        }
      } catch (err: any) {
        console.error("Failed to open media in new tab:", err);
        if (err.name === "NotFoundError" || err.name === "NotAllowedError") {
          globalSyncWarning.value = true;
        }
      }
      return;
    }

    const copyTrigger = target.closest<HTMLElement>("[data-copy-target]");
    if (copyTrigger) {
      e.stopPropagation();
      e.preventDefault();
      const file = props.files[currentActiveIndex];
      if (file) {
        const textToCopy = copyTrigger.dataset.copyTarget === "path" ? file.id : file.name;
        const copied = await copyText(textToCopy);
        if (copied && copyTrigger.tagName === "BUTTON") {
          showCopiedState(copyTrigger);
        }
      }
      return;
    }

    if (target.closest(".desc-more")) {
      // GLightbox replaces the description markup when expanding it; re-apply
      // the metadata row that was rendered after the media finished loading.
      setTimeout(() => {
        const metaEl = document.querySelector(".gslide.current .media-meta");
        const cachedMeta = slideMetaCache.get(currentActiveIndex);
        if (metaEl && cachedMeta) {
          metaEl.innerHTML = cachedMeta;
        }
      });
    }
  };
  document.addEventListener("click", globalClickListener);

  lgInstance = GLightbox({
    touchNavigation: true,
    loop: false,
    zoomable: true,
    draggable: true,
  });

  lgInstance.on("slide_changed", (data: any) => {
    currentActiveIndex = data.current.index;
    currentScale = 1;
    updateZoomControlsVisibility();
    const display = document.getElementById("zoom-level-display");
    if (display) {
      display.textContent = "100%";
    }
    const currentSlide = document.querySelector(".gslide.current");
    if (currentSlide) {
      const img = currentSlide.querySelector(".gslide-media img") as HTMLElement;
      if (img) {
        img.style.transform = `scale(1)`;
      }
    }
  });

  lgInstance.on("open", () => {
    currentScale = 1;
    setTimeout(() => {
      setupCustomZoom();
    }, 100);
  });

  lgInstance.on("slide_after_load", async (data: any) => {
    const { slideIndex, slideNode } = data;
    const fileToLoad = props.files[slideIndex];

    if (!fileToLoad || objectUrls.has(slideIndex)) {
      // even if cached, when loaded we might need to apply custom zoom
      if (currentScale !== 1) {
        setTimeout(updateZoom, 50);
      }
      return;
    }

    try {
      // Lazy load the actual file
      const file = await fileToLoad.handle.getFile();
      const objectUrl = URL.createObjectURL(file);
      objectUrls.set(slideIndex, objectUrl);

      const sizeStr = formatBytes(file.size);
      const dateStr = formatDate(file.lastModified);

      const updateMeta = (resolution: string) => {
        const metaHtml = buildMetaHtml(resolution, sizeStr, dateStr);
        slideMetaCache.set(slideIndex, metaHtml);
        const metaEl = slideNode.querySelector(".media-meta");
        if (metaEl) {
          metaEl.innerHTML = metaHtml;
        }
      };

      // Find the inner image or video element
      if (fileToLoad.type === "image") {
        const img = slideNode.querySelector("img");
        if (img) {
          img.addEventListener(
            "load",
            () => {
              updateMeta(`${img.naturalWidth} × ${img.naturalHeight}`);
              // Refresh glightbox image zoom state if naturalWidth > offsetWidth
              if (img.naturalWidth > img.offsetWidth) {
                img.classList.add("zoomable");
              }
            },
            { once: true },
          );
          img.src = objectUrl;
        }
      } else if (fileToLoad.type === "video") {
        const video = slideNode.querySelector("video.gvideo-local");
        if (video) {
          video.addEventListener(
            "loadedmetadata",
            () => {
              updateMeta(`${video.videoWidth} × ${video.videoHeight}`);
            },
            { once: true },
          );
          video.src = objectUrl;
          video.load();
        } else {
          const source = slideNode.querySelector("source");
          if (source) {
            const parentVideo = source.parentElement as HTMLVideoElement;
            if (parentVideo) {
              parentVideo.addEventListener(
                "loadedmetadata",
                () => {
                  updateMeta(`${parentVideo.videoWidth} × ${parentVideo.videoHeight}`);
                },
                { once: true },
              );
            }
            source.src = objectUrl;
            if (parentVideo) {
              parentVideo.load();
            }
          }
        }
      }
    } catch (err: any) {
      console.error("Failed to lazy load media for lightbox:", err);
      if (err.name === "NotFoundError" || err.name === "NotAllowedError") {
        globalSyncWarning.value = true;
      }
      const metaEl = slideNode.querySelector(".media-meta");
      if (metaEl) {
        metaEl.innerHTML = "加载信息失败";
      }
    }
  });

  lgInstance.on("slide_removed", (index: number) => {
    // Unload specific slide if glightbox removes it from DOM
    const url = objectUrls.get(index);
    if (url) {
      URL.revokeObjectURL(url);
      objectUrls.delete(index);
    }
  });

  lgInstance.on("close", () => {
    // Unload all dynamically created Object URLs when gallery closes
    for (const [index, url] of objectUrls.entries()) {
      URL.revokeObjectURL(url);
    }
    objectUrls.clear();
    slideMetaCache.clear();
    currentScale = 1;
  });
});

onUnmounted(() => {
  if (globalClickListener) {
    document.removeEventListener("click", globalClickListener);
  }
  if (wheelListener) {
    window.removeEventListener("wheel", wheelListener);
  }
  if (lgInstance) {
    lgInstance.destroy();
  }
});

// Virtual List setup
const containerWidth = ref(0);

const columns = computed(() => {
  if (!containerWidth.value) {
    return 1;
  }
  const availableWidth = containerWidth.value - 32; // p-4 adds 16px padding on left/right
  const cols = Math.floor((availableWidth + 16) / (props.gridSize + 16));
  return Math.max(1, cols);
});

const rowHeight = computed(() => {
  if (!containerWidth.value) {
    return props.gridSize + 16;
  }
  const availableWidth = containerWidth.value - 32;
  const cols = columns.value;
  const itemWidth = (availableWidth - (cols - 1) * 16) / cols;
  return itemWidth + 16; // aspect-square item height + 16px row gap
});

const rows = computed(() => {
  const result = [];
  const cols = columns.value;
  for (let i = 0; i < props.files.length; i += cols) {
    result.push(props.files.slice(i, i + cols));
  }
  return result;
});

const { list, containerProps, wrapperProps } = useVirtualList(rows, {
  itemHeight: () => rowHeight.value,
  overscan: 5,
});

const { width } = useElementSize(containerProps.ref);
watch(
  width,
  (newWidth) => {
    containerWidth.value = newWidth;
  },
  { immediate: true },
);
</script>

<template>
  <div v-bind="containerProps" class="h-full overflow-y-auto p-4 custom-scrollbar">
    <div
      v-if="files.length === 0"
      class="flex flex-col items-center justify-center h-full text-base-content/50"
    >
      <Icon icon="heroicons-outline:inbox" class="h-16 w-16 mb-4" />
      <p class="text-lg font-medium">No media files found</p>
      <p class="text-sm">Select a directory or adjust your search.</p>
      <a
        href="https://github.com/lovetingyuan/gallery-browser"
        target="_blank"
        rel="noopener noreferrer"
        class="mt-6 text-base-content/50 hover:text-base-content transition-colors"
        title="GitHub Repository"
      >
        <Icon icon="mdi:github" class="h-8 w-8" />
      </a>
    </div>

    <div v-else v-bind="wrapperProps">
      <div
        v-for="row in list"
        :key="row.index"
        class="grid gap-4 mb-4"
        :style="{
          gridTemplateColumns: `repeat(${columns}, 1fr)`,
          height: `${rowHeight - 16}px`,
        }"
      >
        <MediaCard
          v-for="(file, i) in row.data"
          :key="file.id"
          :file="file"
          @click="openLightbox(row.index * columns + i)"
        />
      </div>
    </div>
  </div>
</template>

<style scoped>
.custom-scrollbar::-webkit-scrollbar {
  width: 8px;
}

.custom-scrollbar::-webkit-scrollbar-track {
  background: transparent;
}

.custom-scrollbar::-webkit-scrollbar-thumb {
  background-color: rgba(156, 163, 175, 0.5);
  border-radius: 4px;
}
</style>
