# GP-50 Ultimate — Android v0.2
Abra a pasta no Android Studio (JDK 17, NDK e CMake 3.22 instalados pelo SDK Manager). O Gradle baixa o Oboe 1.9.0.

Implementado: LIVE, 8 cenas, footswitches A/B, MIDI USB (CC 80–83, PC 0–7), motor C++/Oboe
(Drive 1/2, Boost, Delay e Reverb com cauda preservada, Global EQ de 6 bandas, limitador), perfis de EQ.

Testes: `./gradlew :app:testDebugUnitTest` (footswitches) e, no PC, `cd native-tests && g++ -std=c++17 -O2 -I../app/src/main/cpp dsp_test.cpp -o dsp_test && ./dsp_test` (DSP).
NÃO compilado para Android nem testado em aparelho. Sem SysEx, NAM/SnapTone, persistência, serviço em segundo plano.

## Gerar o APK
- Android Studio: Build > Build APK(s). O arquivo sai em app/build/outputs/apk/debug/app-debug.apk.
- Sem instalar nada: suba esta pasta para um repositório no GitHub; em Actions > Build APK > Run workflow, baixe o artefato "gp50-ultimate-apk".
