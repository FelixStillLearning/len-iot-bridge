# len-iot-bridge

Repositori eksplorasi dan implementasi komunikasi IoT/sistem terdistribusi berbasis **C++17**, mencakup **OpenDDS (RTPS pub/sub)**, **gRPC + Protobuf**, **WebSocket bridge**, contoh proyek C++ modern (Conan + CMake + Docker), serta latihan OOP C++.

---

## Struktur Proyek

- `project-exercise/build-opendds-project/` — Demo pub/sub **OpenDDS** (publisher sensor & subscriber monitor) dengan discovery RTPS brokerless (`idl/SensorData.idl`, `rtps.ini`).
- `project-exercise/build-gRPC-Project/` — Server gateway **gRPC + Protobuf** yang menerima data suhu via HTTP/2 pada port `50051` (`proto/Sensor.proto`, `src/grpc_server.cpp`).
- `project-exercise/build-WebScoket-project/` — Bridge **gRPC + WebSocket** (`src/bridge.cpp`, `src/grpc_server.cpp`, `src/ws_server.cpp`, `proto/Sensor.proto`).
- `project-exercise/CPP_OOP/` — Kumpulan latihan konsep OOP C++ (class, constructor, encapsulation, inheritance, polymorphism, pointer, static member).
- `project-example/cpp-simple-project-main/` — Contoh struktur proyek C++ dengan Conan, Docker, dan konfigurasi RTPS.

---

## Teknologi

- **Bahasa**: C++17
- **Protokol & Middleware**: OpenDDS (RTPS), gRPC, Protocol Buffers, WebSocket
- **Build & Packaging**: CMake, Conan, Docker & Docker Compose

---

## Cara Menjalankan

### Prasyarat
- **Workflow Docker**: Docker Engine & Docker Compose
- **Workflow Lokal**: CMake 3.15+, compiler C++17, Conan, dan OpenDDS (khusus `build-opendds-project`)

### 1. gRPC Gateway (`project-exercise/build-gRPC-Project`)
```bash
cd project-exercise/build-gRPC-Project

# Docker
docker compose up --build

# Atau lokal
conan install . --output-folder=build --build=missing
cmake --preset conan-release
cmake --build --preset conan-release
./build/Release/grpc_gateway
```
Server berjalan di port `50051`.

### 2. OpenDDS Pub/Sub (`project-exercise/build-opendds-project`)
```bash
cd project-exercise/build-opendds-project

# Docker (menjalankan service monitor & sensor)
docker compose up --build

# Atau lokal (2 terminal)
mkdir -p build && cd build
cmake .. && make -j$(nproc)
./subscriber -DCPSConfigFile ../rtps.ini
# Terminal kedua:
./publisher -DCPSConfigFile ../rtps.ini
```

### 3. WebSocket + gRPC Bridge (`project-exercise/build-WebScoket-project`)
```bash
cd project-exercise/build-WebScoket-project
docker compose up --build
```
