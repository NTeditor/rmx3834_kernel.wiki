# Как собрать?

## Подготовка

```bash
git clone https://github.com/NTeditor/rmx3834_kernel.git
cd rmx3834_kernel
./docker-setup.sh
```

## Конфигация

1. Загрузка базовой конфигации `./docker-run.sh make rmx3834_defconfig`.
2. Конфигурация ядра (опционально) `./docker-run.sh make nconfig`.

### Переключение на Thin LTO

```bash
./docker-run.sh ./scripts/config --file "out/.config" -e "CONFIG_THINLTO"
./docker-run.sh make olddefconfig
```

## Сборка

- Сборка Image - `./docker-run.sh make -j$(nproc) Image`
- Сборка device tree - `./docker-run.sh -j$(nproc) make dtbs`
- Сборка модулей ядра (.ko) - `./docker-run.sh -j$(nproc) make modules`
- Все - `./docker-run.sh make -j$(nproc) all`

## Итоговые файлы

- Image - `out/arch/arm64/boot/Image`
- Device tree - `out/arch/arm64/boot/dtb`
- Модули ядра (.ko) - `find out/ -name "*.ko" -type f`
