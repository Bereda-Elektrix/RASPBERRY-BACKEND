# Raspberry Pi: kamera termowizyjna, radar i serwa

Backend w Pythonie (**FastAPI**), który na Raspberry Pi steruje kamerą termowizyjną i radarem na serwach. Kamera wykrywa ciepły, poruszający się obiekt i podąża za nim, a obraz i pomiary trafiają na żywo do klienta przez WebSocket.

```
kamera MI48 + 2 serwa ── s.py ─────────────────┐
                                               ├── main_api.py (FastAPI) ── REST / WebSocket ── klient
radar XM125 (I2C) + serwo ── radar_servo_scan.py ┘
```

## Funkcje

- śledzenie celu na podstawie temperatury i ruchu, z przewidywaniem pozycji i skanowaniem po jego utracie
- skanowanie otoczenia radarem w zadanym zakresie kątów i odległości
- łączenie danych: radar może podążać za celem z kamery
- kamera i radar jako osobne procesy nadzorowane przez API; błąd jednego nie zatrzymuje drugiego
- ponawianie konfiguracji radaru po błędzie komunikacji

**Technologie:** Python, FastAPI, asyncio, WebSocket, OpenCV, NumPy, I2C, GPIO

## API

| Metoda | Ścieżka | Opis |
|---|---|---|
| GET | `/health`, `/status`, `/live` | stan usługi i ostatnie pomiary |
| GET | `/camera/frame.jpg`, `/video_feed` | obraz z kamery |
| POST | `/camera/servo`, `/camera/orientation` | ustawienie kamery |
| POST | `/radar/servo`, `/radar/selftest` | sterowanie serwem radaru |
| POST | `/radar/scan/configure`, `/radar/scan/start`, `/radar/scan/stop` | skanowanie radarem |
| POST | `/tracking/start`, `/tracking/stop` | śledzenie celu |
| WS | `/ws`, `/ws/live` | sterowanie i dane na żywo |

Po uruchomieniu dokumentacja OpenAPI jest pod `/docs`.

## Uruchomienie

```bash
python -m venv --system-site-packages .venv
.venv/bin/pip install -r requirements.txt
./run.sh
```

Bez podłączonego sprzętu samo API można uruchomić tak:

```bash
AUTO_START_CAMERA=0 AUTO_START_RADAR=0 ./run.sh
```

Serwa kamery są na GPIO 17 i 27, serwo radaru na GPIO 22. API nie ma logowania, więc używaj go tylko w zaufanej sieci.

## Kod zewnętrzny

Katalog `senxor` to biblioteka producenta kamery, Meridian Innovation Ltd.
