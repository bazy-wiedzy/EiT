# Narzędzia (wszystkie darmowe)

## Symulacja obwodów

| Narzędzie | Do czego | Link |
|---|---|---|
| **LTspice** | Główny symulator analogowy: punkt pracy, analiza AC, transient, szumy | [analog.com/ltspice](https://www.analog.com/en/resources/design-tools-and-calculators/ltspice-simulator.html) |
| **ngspice** | Otwartoźródłowy SPICE, sterowany netlistą; zintegrowany z KiCad | [ngspice.sourceforge.io](https://ngspice.sourceforge.io/) |
| **Falstad Circuit Simulator** | Animowany symulator w przeglądarce — świetny do budowania intuicji | [falstad.com/circuit](https://www.falstad.com/circuit/) · [gotowe przykłady](https://falstad.com/circuit/e-index.html) |
| **CircuitLab** | Symulator w przeglądarce (wersja darmowa ograniczona), powiązany z *Ultimate Electronics* | [circuitlab.com](https://www.circuitlab.com/) |

## Technika cyfrowa i HDL

| Narzędzie | Do czego | Link |
|---|---|---|
| **Logisim-evolution** | Projektowanie i symulacja układów logicznych, eksport do VHDL | [github.com/logisim-evolution](https://github.com/logisim-evolution/logisim-evolution) |
| **Digital** (H. Neemann) | Nowocześniejsza alternatywa dla Logisim, z eksportem do HDL | [github.com/hneemann/Digital](https://github.com/hneemann/Digital) |
| **nand2tetris Hardware Simulator** | Symulator HDL do kursu nand2tetris | [nand2tetris.org](https://www.nand2tetris.org/) |
| **Icarus Verilog** | Symulator Verilog do testbenchy z modułu 17 (`bash modules/17-fpga-hdl/hdl/run_tests.sh`) | [steveicarus.github.io/iverilog](https://steveicarus.github.io/iverilog/) |
| **EDA Playground** | Symulatory HDL w przeglądarce, bez instalacji | [edaplayground.com](https://edaplayground.com) |
| **OSS CAD Suite** | Otwarty zestaw FPGA: Yosys (synteza), nextpnr (implementacja), symulatory, GTKWave | [github.com/YosysHQ/oss-cad-suite-build](https://github.com/YosysHQ/oss-cad-suite-build) |

## Projektowanie PCB

| Narzędzie | Do czego | Link |
|---|---|---|
| **KiCad** | Schematy, PCB, symulacja przez ngspice | [kicad.org](https://www.kicad.org/) |
| **Dokumentacja KiCad** | Edytor schematów i PCB, kalkulator ścieżek, eksport produkcyjny | [docs.kicad.org](https://docs.kicad.org/) |

## Radio i pomiary w.cz. (moduły 11–13)

| Narzędzie | Do czego | Link |
|---|---|---|
| **scikit-rf** | Parametry S, pliki Touchstone, wykres Smitha w Pythonie | [scikit-rf.readthedocs.io](https://scikit-rf.readthedocs.io) |
| **PySDR** (podręcznik z kodem) | Przetwarzanie próbek I/Q z odbiorników SDR w Pythonie | [pysdr.org](https://pysdr.org) |
| **PyVISA** | Sterowanie przyrządami pomiarowymi (moduł 08) | [pyvisa.readthedocs.io](https://pyvisa.readthedocs.io/) |

## Programowanie (moduł 19)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **GCC / Clang** | Kompilacja C na komputerze, sanitizery (`-fsanitize=address,undefined`) | W systemie (Linux, macOS), na Windows przez WSL lub [MSYS2](https://www.msys2.org/) |
| **GNU make** | Budowanie projektów | [gnu.org/software/make](https://www.gnu.org/software/make/) |
| **GDB** | Debuger (także dla mikrokontrolerów przez OpenOCD) | [sourceware.org/gdb](https://sourceware.org/gdb/) |
| **Git** | Kontrola wersji | [git-scm.com](https://git-scm.com/) |
| **Visual Studio Code** | Edytor z obsługą C, Pythona, git i debugera | [code.visualstudio.com](https://code.visualstudio.com/) |
| **pytest** | Testy jednostkowe w Pythonie | [docs.pytest.org](https://docs.pytest.org/en/stable/) |

## Projektowanie układów scalonych (ścieżka magisterska, M03)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **IIC-OSIC-TOOLS** | Kontener z kompletem otwartych narzędzi i PDK (xschem, ngspice, Magic, KLayout, Netgen, LibreLane, OpenROAD) | [github.com/iic-jku/IIC-OSIC-TOOLS](https://github.com/iic-jku/IIC-OSIC-TOOLS) |
| **xschem** | Schematy i testbenche do ngspice | [sourceforge.net/projects/xschem](https://sourceforge.net/projects/xschem/) |
| **LibreLane** | Przepływ RTL → GDSII (następca OpenLane) | [github.com/librelane/librelane](https://github.com/librelane/librelane) |
| **OpenROAD** | Implementacja fizyczna i analiza czasowa | [openroad.readthedocs.io](https://openroad.readthedocs.io/) |

## Mikrofale i metody pola (ścieżka magisterska, M04)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **openEMS** | Symulator FDTD 3D (Python/Matlab): anteny, filtry, struktury na PCB | [openems.de](https://openems.de) |
| **scikit-rf** | Parametry S, kalibracja analizatora wektorowego, de-embedding | [scikit-rf.readthedocs.io](https://scikit-rf.readthedocs.io) |
| **NanoVNA** (sprzęt) | Tani analizator wektorowy do pomiarów filtrów i anten | — |

## Radio programowalne (ścieżka magisterska, M05)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **GNU Radio** (z GNU Radio Companion) | Grafy przepływu, gotowe bloki DSP, własne bloki w Pythonie | [wiki.gnuradio.org](https://wiki.gnuradio.org/index.php/Your_First_Flowgraph) |
| **pyadi-iio** | Sterowanie ADALM-Pluto z Pythona | [wiki.analog.com/plutosdr](https://wiki.analog.com/plutosdr) |
| **pyrtlsdr** i sterowniki RTL-SDR | Odbiór próbek z RTL-SDR w Pythonie | [rtl-sdr.com — Quick Start Guide](https://www.rtl-sdr.com/rtl-sdr-quick-start-guide/) |

## Sterowanie i uczenie maszynowe (ścieżka magisterska, M06)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **python-control** | Transmitancje, przestrzeń stanów, LQR, zapasy stabilności | [python-control.readthedocs.io](https://python-control.readthedocs.io) |
| **CMSIS-NN** | Wydajne jądra sieci neuronowych int8 dla Cortex-M | [github.com/ARM-software/CMSIS-NN](https://github.com/ARM-software/CMSIS-NN) |

## Łączność (ścieżka magisterska, M02)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **NVIDIA Sionna** | Symulacja warstwy fizycznej: MIMO, OFDM, LDPC i kody polarne 5G | [github.com/NVlabs/sionna](https://github.com/NVlabs/sionna) |

## Audio i akustyka (moduł 24)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **REW (Room EQ Wizard)** | Pomiar charakterystyk głośników i pomieszczeń, odpowiedź impulsowa, czas pogłosu | [roomeqwizard.com](https://roomeqwizard.com) |

## Systemy wbudowane i Linux (moduł 26)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **FreeRTOS** | Jądro czasu rzeczywistego dla mikrokontrolerów | [FreeRTOS Kernel Book (GitHub)](https://github.com/FreeRTOS/FreeRTOS-Kernel-Book) |
| **Buildroot** | Budowa obrazu Linuksa (toolchain, jądro, bootloader, system plików) | [buildroot.org](https://buildroot.org/downloads/manual/manual.html) |
| **rt-tests (cyclictest)** | Pomiar opóźnień Linuksa czasu rzeczywistego | [wiki.linuxfoundation.org](https://wiki.linuxfoundation.org/realtime/documentation/howto/tools/cyclictest/start) |

## Obraz i wideo (moduł 27)

| Narzędzie | Do czego |
|---|---|
| **scipy.ndimage** | Filtracja, morfologia, etykietowanie obiektów (w ćwiczeniach) |
| **FFmpeg** | Kodowanie i dekodowanie wideo/audio, analiza strumieni, transmisja |

## Bezpieczeństwo (moduł 28)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **OpenSSL** | Klucze, certyfikaty, prywatne CA, test połączeń TLS (`openssl s_client`) | [openssl.org](https://www.openssl.org/) |
| **MCUboot** | Bezpieczny bootloader z podpisanymi obrazami (narzędzie `imgtool`) | [docs.mcuboot.com](https://docs.mcuboot.com/) |
| **Wireshark** | Analiza ruchu sieciowego, w tym uzgadniania TLS | [wireshark.org](https://www.wireshark.org/) |
| **ChipWhisperer** | Analiza mocy i wstrzykiwanie błędów | [GitHub](https://github.com/newaetech/chipwhisperer) |

## Napędy elektryczne (moduł 29)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **SimpleFOC** | Otwarta biblioteka FOC dla BLDC i silników krokowych (Arduino, PlatformIO) | [docs.simplefoc.com](https://docs.simplefoc.com/) |
| **scipy / numpy** | Symulacja modeli silników i pętli regulacji (w ćwiczeniach) | — |

## Sieci przemysłowe i IoT (moduł 30)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **pymodbus** | Klient i serwer Modbus RTU/TCP w Pythonie, symulator urządzeń | [github.com/pymodbus-dev/pymodbus](https://github.com/pymodbus-dev/pymodbus) |
| **Eclipse Mosquitto** | Broker MQTT z TLS i listami dostępu | [mosquitto.org](https://mosquitto.org/) |
| **open62541** | Otwarty stos OPC UA w C (także na mikrokontrolery) | [open62541.org](https://www.open62541.org/) |
| **SOEM** | Otwarty sterownik (master) EtherCAT | [github.com/OpenEtherCATsociety/SOEM](https://github.com/OpenEtherCATsociety/SOEM) |
| **OpenThread / OTNS** | Stos Thread i symulator sieci | [openthread.io](https://openthread.io/) |
| **Wireshark** | Analiza Modbus TCP, MQTT, OPC UA, PROFINET, EtherCAT | [wireshark.org](https://www.wireshark.org/) |

## Elektronika samochodowa (moduł 31)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **SocketCAN + can-utils** | CAN i CAN FD w Linuksie (`candump`, `cansend`, wirtualny `vcan`) | [docs.kernel.org — SocketCAN](https://docs.kernel.org/networking/can.html) |
| **python-can** | Obsługa interfejsów CAN z Pythona | [python-can.readthedocs.io](https://python-can.readthedocs.io/) |
| **udsoncan + can-isotp** | Klient UDS i transport ISO-TP w Pythonie | [udsoncan.readthedocs.io](https://udsoncan.readthedocs.io/) |
| **cantools** | Pliki DBC: dekodowanie i kodowanie sygnałów CAN | [github.com/cantools/cantools](https://github.com/cantools/cantools) |

## Fotowoltaika i magazyny energii (moduł 32)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **PVGIS** | Dane promieniowania i symulacja uzysku dla dowolnej lokalizacji (także API) | [joint-research-centre.ec.europa.eu/pvgis-online-tool_en](https://joint-research-centre.ec.europa.eu/pvgis-online-tool_en) |
| **pvlib python** | Położenie Słońca, modele nieba, model jednodiodowy, symulacja systemów PV | [pvlib-python.readthedocs.io](https://pvlib-python.readthedocs.io/en/stable/user_guide/modeling_topics/singlediode.html) |

## Testowanie i niezawodność (moduł 33)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **scipy.stats / numpy** | Rozkłady, estymacja Weibulla, przedziały ufności (w ćwiczeniach) | — |
| **OpenOCD** | Dostęp JTAG: programowanie, debugowanie, operacje boundary scan | [openocd.org](https://openocd.org/) |

## Radiolokacja, GNSS i sieci 5G (ścieżka magisterska, M07–M08)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **GNSS-SDR** | Programowy odbiornik GNSS (akwizycja, śledzenie, pozycja) z nagrań SDR | [gnss-sdr.org](https://gnss-sdr.org) |
| **Open5GS** | Otwarty rdzeń 5G (AMF, SMF, UPF…) | [open5gs.org](https://open5gs.org) |
| **srsRAN Project** | Otwarta stacja bazowa 5G (CU/DU), tryb symulowany ZeroMQ | [docs.srsran.com](https://docs.srsran.com/projects/project) |

## Aparatura biomedyczna i czujniki (ścieżka magisterska, M09–M10)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **wfdb** (Python) | Odczyt zapisów i adnotacji z baz PhysioNet | [PhysioNet](https://physionet.org/) |
| **AHRS** (Python) | Filtry orientacji (Madgwick, Mahony, EKF) do porównań | [ahrs.readthedocs.io](https://ahrs.readthedocs.io) |
| **TensorFlow Lite for Microcontrollers** | Wnioskowanie sieci neuronowych na mikrokontrolerach | [GitHub](https://github.com/tensorflow/tflite-micro) |

## Akceleratory AI i fotonika krzemowa (ścieżka magisterska, M11–M12)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **PyTorch** | Trening, kwantyzacja i eksport modeli do akceleratorów | [pytorch.org](https://pytorch.org) |
| **CMSIS-NN** | Jądra int8 dla Cortex-M | [GitHub](https://github.com/ARM-software/CMSIS-NN) |
| **aihwkit** | Symulacja obliczeń analogowych w pamięci | [GitHub](https://github.com/IBM/aihwkit) |
| **KLayout + SiEPIC-Tools** | Topografia, weryfikacja i symulacja obwodów fotonicznych | [GitHub](https://github.com/SiEPIC/SiEPIC-Tools) |
| **SiEPIC EBeam PDK** | Otwarty PDK fotoniczny | [GitHub](https://github.com/siepic/SiEPIC_EBeam_PDK) |
| **gdsfactory** | Projektowanie układów fotonicznych w Pythonie | [GitHub](https://github.com/gdsfactory/gdsfactory) |

## Elektronika kosmiczna i technika kwantowa (ścieżka magisterska, M13–M14)

| Narzędzie | Do czego | Gdzie |
|---|---|---|
| **SPENVIS** | Dawki, widma LET, trajektorie | [spenvis.oma.be](https://spenvis.oma.be/) |
| **skyfield** | Przeloty satelitów z elementów TLE | biblioteka Pythona (`pip install skyfield`) |
| **F Prime** | Szkielet oprogramowania lotnego (NASA JPL) | [dokumentacja](https://fprime.jpl.nasa.gov/devel/docs/reference/system-functional/ccsds-protocol/) |
| **Qiskit / Cirq** | Obwody kwantowe, symulatory z szumem | biblioteki Pythona (`pip install qiskit`, `pip install cirq`) |
| **scqubits** | Widma kubitów nadprzewodzących | biblioteka Pythona (`pip install scqubits`) |

## Obliczenia i analiza danych

| Narzędzie | Do czego |
|---|---|
| **Python + NumPy, SciPy, Matplotlib** | Rachunki zespolone, wykresy Bodego, FFT, filtry, porównanie wyników z symulacją |
| **SymPy** | Obliczenia symboliczne: rozwiązywanie układów równań obwodu, transformata Laplace'a |
| **Jupyter** | Notatniki łączące teorię, rachunki i wykresy |

Szybka instalacja:

```bash
pip install numpy scipy matplotlib sympy jupyter
```

## Laboratorium domowe (od modułu 03–04)

Na początek wystarczy:

- multimetr,
- płytka stykowa i przewody,
- zestaw rezystorów, kondensatorów, diod, tranzystorów (BJT i MOSFET), kilka wzmacniaczy operacyjnych,
- zasilacz laboratoryjny lub zasilanie niskonapięciowe,
- generator funkcyjny (może być tani moduł DDS),
- oscyloskop — nie jest niezbędny na starcie, ale bardzo przyspiesza naukę od modułu 04.

Dalej, zależnie od modułów: płytka z mikrokontrolerem i debuger (09), analizator stanów logicznych (09, 17), tani odbiornik SDR i analizator obwodów typu NanoVNA (11–13), płytka FPGA (17), stacja lutownicza na gorące powietrze (16).
