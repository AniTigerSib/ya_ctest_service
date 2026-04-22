# Порядок тестирования
- Будет поднята ubuntu 22.04
- На неё установятся:
  * postgresql 16.1
  * cmake
  * conan 
  * утилита psql
- Далее из корня репозитория будет вызван скрипт:

```bash
conan install . --output-folder=build --build=missing
cmake -S . -B build -DCMAKE_TOOLCHAIN_FILE=build/conan_toolchain.cmake -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

Тестирующая система будет ожидать, что в директории build появится бинарник с именем server, который будет запускаться при тестировании.

