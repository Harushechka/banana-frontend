<template>
  <div class="min-h-screen bg-gray-50 p-6 font-sans">
    <div class="max-w-4xl mx-auto">
      <header class="mb-6">
        <h1 class="text-3xl font-bold">Информационная система языковой модели </h1>
        <p class="text-sm text-gray-600 mt-1">Загрузка PDF → OCR → Извлечение задач → Экспорт</p>
      </header>

      <section class="bg-white rounded-2xl p-6 shadow mb-6">
        <h2 class="text-xl font-semibold mb-3">Загрузить файл (PDF)</h2>
<div class="text-red-500 text-3xl font-bold">
  Tailwind работает!
</div>

        <div class="flex gap-4 items-center">
          <label class="flex-1">
            <input type="file" accept="application/pdf" @change="handleFile" class="hidden" />
            <div class="border-dashed border-2 border-gray-300 rounded p-6 text-center cursor-pointer">
              <div v-if="file">
                <div class="font-medium">{{ file.name }}</div>
                <div class="text-xs text-gray-500">{{ Math.round(file.size / 1024) }} KB</div>
                <div class="text-xs text-gray-400 mt-2">Нажмите чтобы заменить файл</div>
              </div>
              <div v-else>
                Перетащите PDF сюда или нажмите, чтобы выбрать
                <div class="text-xs text-gray-400 mt-2">Поддерживается максимум 1 ГБ</div>
              </div>
            </div>
          </label>

          <div class="w-48 flex-shrink-0">
            <button
              :disabled="processing || !file"
              @click="startProcessing"
              class="w-full py-2 rounded-xl bg-indigo-600 text-white disabled:opacity-50"
            >
              {{ processing ? "Обрабатывается..." : "Начать" }}
            </button>

            <button v-if="processing" @click="cancelProcessing" class="w-full mt-2 py-2 rounded-xl border">
              Отменить
            </button>
          </div>
        </div>

        <div class="mt-4">
          <div class="h-3 bg-gray-200 rounded overflow-hidden">
            <div class="h-full bg-indigo-500" :style="{ width: progress + '%' }"></div>
          </div>
          <div class="text-xs text-gray-500 mt-1">Прогресс: {{ progress }}%</div>
        </div>
      </section>

      <section class="grid grid-cols-1 md:grid-cols-3 gap-6">
        <div class="md:col-span-2 bg-white rounded-2xl p-6 shadow">
          <h3 class="text-lg font-semibold mb-3">Результат (текст)</h3>
          <textarea
            v-model="resultText"
            rows="12"
            class="w-full p-3 border rounded text-sm font-mono"
            placeholder="Здесь появится извлечённый текст..."
          ></textarea>

          <div class="flex gap-2 mt-3">
            <button
              :disabled="!resultText"
              @click="exportTxt"
              class="py-2 px-3 rounded bg-green-600 text-white disabled:opacity-50"
            >
              Экспорт в .txt
            </button>

            <button
              :disabled="!resultText"
              @click="copyText"
              class="py-2 px-3 rounded border"
            >
              Копировать
            </button>
          </div>

          <div class="mt-6">
            <h4 class="font-semibold">Автоматически извлечённые задачи</h4>
            <div v-if="tasks.length === 0" class="text-sm text-gray-500 mt-2">Задачи не найдены.</div>
            <ul v-else class="list-disc pl-5 mt-2 text-sm">
              <li v-for="(t, i) in tasks" :key="i">{{ t }}</li>
            </ul>
          </div>
        </div>

        <aside class="bg-white rounded-2xl p-6 shadow">
          <h3 class="text-lg font-semibold mb-3">История загрузок</h3>

          <ul class="space-y-3">
            <li
              v-for="item in history"
              :key="item.id"
              class="flex items-start justify-between gap-3"
            >
              <div>
                <div class="font-medium text-sm">{{ item.name }}</div>
                <div class="text-xs text-gray-500">{{ new Date(item.createdAt).toLocaleString() }}</div>
                <div v-if="item.url" class="text-xs mt-1">
                  <a :href="item.url" target="_blank" class="underline text-indigo-600">Скачать</a>
                </div>
              </div>

              <button
                @click="removeHistory(item.id)"
                class="text-xs px-2 py-1 rounded border"
              >
                Удалить
              </button>
            </li>
          </ul>
        </aside>
      </section>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      file: null,
      progress: 0,
      processing: false,
      resultText: "",
      tasks: [],
      xhr: null,
      history: [],
    };
  },
  mounted() {
    const h = localStorage.getItem("banana_history_vue");
    if (h) this.history = JSON.parse(h);
    else
      this.history = [
        {
          id: "banana-docx-example",
          name: "банана.docx",
          url: "/mnt/data/банана.docx",
          createdAt: new Date().toISOString(),
        },
      ];
  },
  watch: {
    history: {
      handler(v) {
        localStorage.setItem("banana_history_vue", JSON.stringify(v));
      },
      deep: true,
    },
  },

  methods: {
    handleFile(e) {
      this.file = e.target.files[0];
    },

    removeHistory(id) {
      this.history = this.history.filter((i) => i.id !== id);
    },

    exportTxt() {
      const blob = new Blob([this.resultText], { type: "text/plain;charset=utf-8" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "extracted.txt";
      a.click();
      URL.revokeObjectURL(url);
    },

    copyText() {
      navigator.clipboard.writeText(this.resultText);
    },

    startProcessing() {
      if (!this.file) return alert("Выберите PDF-файл");

      this.processing = true;
      this.progress = 0;
      this.resultText = "";
      this.tasks = [];

      const form = new FormData();
      form.append("file", this.file);

      const xhr = new XMLHttpRequest();
      this.xhr = xhr;

      xhr.open("POST", "/api/process");

      xhr.upload.onprogress = (e) => {
        if (e.lengthComputable) this.progress = Math.round((e.loaded / e.total) * 100);
      };

      xhr.onload = () => {
        this.processing = false;
        if (xhr.status >= 200 && xhr.status < 300) {
          const r = JSON.parse(xhr.responseText);
          this.resultText = r.text || "";
          this.tasks = r.tasks || [];

          this.history.unshift({
            id: "h_" + Date.now(),
            name: this.file.name,
            createdAt: new Date().toISOString(),
          });
        } else {
          this.resultText = "Ошибка сервера";
        }
      };

      xhr.onerror = () => {
        this.processing = false;
        this.resultText = "Ошибка сети";
      };

      xhr.send(form);
    },

    cancelProcessing() {
      if (this.xhr) this.xhr.abort();
      this.processing = false;
      this.progress = 0;
      this.resultText = "Отменено пользователем";
    },
  },
};
</script>

<style scoped>
</style>
