# Сборка и установка llama.cpp на Arch Linux (CUDA, RTX 5060)

Руководство для Arch Linux с видеокартой RTX 5060 (архитектура Blackwell, compute capability 12.0, `sm_120`) и оболочкой fish. Собрано из переписки.

## 1. Драйвер NVIDIA

Blackwell поддерживается только открытыми модулями ядра NVIDIA. Нужен драйвер с CUDA 12.8 или новее.

```bash
sudo pacman -S --needed nvidia-open nvidia-utils
sudo reboot
nvidia-smi   # должна показаться RTX 5060
```

Если у вас не стандартное ядро, ставьте `nvidia-open-dkms` вместо `nvidia-open`.

## 2. Зависимости

```bash
sudo pacman -S --needed base-devel cmake git cuda
```

## 3. Настройка PATH для CUDA

Скрипт `/etc/profile.d/cuda.sh` написан для POSIX sh. В fish его подключать через `source` нельзя: появится ошибка `Unknown command: append_path`. Вместо этого:

```fish
fish_add_path /opt/cuda/bin
set -Ux CUDA_PATH /opt/cuda
nvcc --version
```

`fish_add_path` и `set -U` сохраняются между сессиями, править конфиг не нужно. В bash и zsh используйте `source /etc/profile.d/cuda.sh`.

## 4. Сборка

```fish
git clone https://github.com/ggml-org/llama.cpp
cd llama.cpp

cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=120 -DGGML_NATIVE=ON -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j(nproc)
```

В bash вместо `(nproc)` пишите `$(nproc)`. Бинарники появятся в `build/bin/`: `llama-server`, `llama-cli`, `llama-bench`. Параметр `CUDA_ARCHITECTURES=120` собирает код только под вашу карту, поэтому сборка идёт быстрее.

Проверка:

```bash
./build/bin/llama-server --version
./build/bin/llama-bench -m model.gguf -ngl 99
```

В логе загрузки модели должна быть строка с `NVIDIA GeForce RTX 5060` и `compute capability 12.0`.

## 5. Установка в систему

Просто скопировать `llama-server` в `/usr/local/bin` нельзя: бинарники зависят от библиотек `libllama` и `libggml*`. Выберите один из трёх способов.

### Вариант 1. Установка в /usr/local

```fish
sudo cmake --install build --prefix /usr/local
sudo ldconfig
which llama-server
```

Если появляется ошибка `error while loading shared libraries: libllama.so`, добавьте путь в конфигурацию линкера:

```fish
echo "/usr/local/lib" | sudo tee /etc/ld.so.conf.d/local.conf
sudo ldconfig
```

Удаление:

```fish
sudo xargs rm -v < build/install_manifest.txt
```

### Вариант 2. Установка в домашнюю папку (без sudo)

```fish
cmake --install build --prefix ~/.local
fish_add_path ~/.local/bin
set -Ux LD_LIBRARY_PATH $HOME/.local/lib $LD_LIBRARY_PATH
```

Недостаток: systemd-службы и другие пользователи этих бинарников не увидят.

### Вариант 3. Свой пакет через PKGBUILD (рекомендуется)

Pacman будет отслеживать файлы, удаление и обновление становятся чистыми. Создайте папку, например `~/pkg/llama-cpp-cuda-git`, и положите в неё `PKGBUILD`:

```bash
pkgname=llama.cpp-cuda-local
pkgver=1
pkgrel=1
pkgdesc="llama.cpp built with CUDA for RTX 5060 (sm_120)"
arch=('x86_64')
url="https://github.com/ggml-org/llama.cpp"
license=('MIT')
depends=('cuda' 'curl' 'openmp')
makedepends=('cmake' 'git')
source=("git+https://github.com/ggml-org/llama.cpp.git")
sha256sums=('SKIP')

pkgver() {
  cd llama.cpp
  printf "b%s" "$(git rev-list --count HEAD)"
}

build() {
  source /etc/profile.d/cuda.sh
  cmake -S llama.cpp -B build \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr \
    -DGGML_CUDA=ON \
    -DCMAKE_CUDA_ARCHITECTURES=120 \
    -DGGML_NATIVE=ON \
    -DLLAMA_BUILD_TESTS=OFF
  cmake --build build -j"$(nproc)"
}

package() {
  DESTDIR="$pkgdir" cmake --install build
}
```

Сборка и установка:

```fish
cd ~/pkg/llama-cpp-cuda-git
makepkg -si
```

PKGBUILD выполняется в bash, поэтому внутри него синтаксис остаётся bash-овским (включая `source /etc/profile.d/cuda.sh` и `$(nproc)`), даже если вы запускаете `makepkg` из fish. Если в системе стоит пакет `llama.cpp` из AUR, он может конфликтовать с этим: сначала удалите его.

## 6. Возможные проблемы

**Ошибка про неподдерживаемую версию gcc.** CUDA может быть несовместима с самым новым gcc в Arch. Поставьте gcc14 и укажите его компилятором:

```fish
sudo pacman -S gcc14
rm -rf build
cmake -B build -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES=120 \
  -DCMAKE_C_COMPILER=gcc-14 -DCMAKE_CXX_COMPILER=g++-14 \
  -DCMAKE_CUDA_HOST_COMPILER=g++-14
```

Для PKGBUILD добавьте `gcc14` в `makedepends`, а в начало `build()` строки `export CC=gcc-14 CXX=g++-14`.

**`nvcc: command not found`.** Выполните `fish_add_path /opt/cuda/bin` (fish) или `export PATH=/opt/cuda/bin:$PATH` (bash).

**Квантование KV-кэша с разными типами для K и V** (например, `-ctk q8_0 -ctv q4_0`). Добавьте при конфигурации `-DGGML_CUDA_FA_ALL_QUANTS=ON`, но сборка станет заметно дольше. Для `q8_0` с обеих сторон это не нужно.

## 7. Обновление

Раз в несколько дней. Для флагов вроде `--n-cpu-moe` важна свежая версия.

```fish
cd llama.cpp
git pull
cmake --build build --config Release -j(nproc)
sudo cmake --install build --prefix /usr/local   # для варианта 1
```

Для варианта 3 просто повторите `makepkg -si` в папке с PKGBUILD.

## 8. Запуск сервера

Пример для Qwen3-Coder-30B-A3B (Q4\_K\_M) на 8 ГБ VRAM и 64 ГБ ОЗУ:

```fish
llama-server \
  -m Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf \
  -ngl 99 --n-cpu-moe 36 \
  -c 32768 -fa on \
  -ctk q8_0 -ctv q8_0 \
  -t 8 --jinja \
  --temp 0.7 --top-p 0.8 --top-k 20 --repeat-penalty 1.05 \
  --host 127.0.0.1 --port 8080
```

- `--n-cpu-moe N` выносит экспертов первых N слоёв в ОЗУ. Начните с 36 и уменьшайте число, пока VRAM не заполнится примерно на 7–7,5 ГБ. При ошибке нехватки памяти увеличьте.
- `-t` ставьте равным числу физических ядер.
- `--jinja` нужен для корректных tool calls у агентов вроде Cline.

Сервер отдаёт OpenAI-совместимый API по адресу `http://127.0.0.1:8080/v1`. Его можно указать в Continue, Cline или Aider (ключ API любой).

## 9. Служба systemd (по желанию)

Файл `~/.config/systemd/user/llama.service`:

```ini
[Unit]
Description=llama.cpp server

[Service]
ExecStart=/usr/local/bin/llama-server -m %h/models/Qwen3-Coder-30B-A3B-Instruct-Q4_K_M.gguf -ngl 99 --n-cpu-moe 36 -c 32768 -fa on -ctk q8_0 -ctv q8_0 -t 8 --jinja --host 127.0.0.1 --port 8080
Restart=on-failure

[Install]
WantedBy=default.target
```

Для пакета из варианта 3 замените путь в `ExecStart` на `/usr/bin/llama-server`.

```fish
systemctl --user daemon-reload
systemctl --user enable --now llama.service
journalctl --user -u llama -f
```

Держать сервер постоянно запущенным стоит, только если вы не используете эту же видеокарту под игры: модель занимает VRAM.
