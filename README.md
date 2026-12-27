# 🌡️ CpuTemp - Controlador de Gobernador Root ![Android](https://img.shields.io/badge/Android-181717?style=flat&logo=android&logoColor=green) ![Kotlin](https://img.shields.io/badge/Kotlin-181717?style=flat&logo=kotlin&logoColor=C81AEE) <img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/kotlin/kotlin-original.svg" height="30" alt="Kotlin" /><img src="https://raw.githubusercontent.com/devicons/devicon/master/icons/android/android-original.svg" height="30" alt="Android" />

**🌡️ CpuTemp** Una herramienta avanzada de optimización de hardware para dispositivos Android rooteados. CpuTemp permite la gestión directa de las frecuencias del procesador y las políticas de gobernador mediante perfiles de rendimiento preconfigurados, evitando las restricciones del sistema para mantener un control térmico absoluto.

<a href="https://github.com/Jaypsmall/CpuTemp/releases/download/root/CpuTemp_PRO_v1.3.0.apk">
    <img src="https://img.shields.io/badge/DESCARGAR_CPUTEMP_PRO_v1.3.0_APK-181717?style=flat&logo=android&logoColor=00FF66" alt="Descargar APK" />
  </a>

<p>
  <a href="https://github.com/Jaypsmall/CpuTemp/issues/new">
    <img src="https://img.shields.io/badge/🐛_Reportar_fallo_/_Sugerir-1F2937?style=flat&logo=github&logoColor=yellow" alt="Reportar fallo o sugerir">
  </a>
  <a href="https://github.com/Jaypsmall/CpuTemp/discussions">
    <img src="https://img.shields.io/badge/💬_Discussions-Feedback_y_PRs-111827?style=flat&logo=githubdiscussions&logoColor=FFD000" alt="Discussions">
  </a>
</p>

---

<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/dca9957f-5178-4293-a415-e4dc177c667e" width="45%" />
<img src="https://github.com/user-attachments/assets/d067f141-acf3-420e-8271-89ae16f0cf77" width="45%" />

<p align="center" width="100%">
<img src="https://github.com/user-attachments/assets/2f51b114-ed52-4dab-840c-70d50918a693" width="45%" />
<img src="https://github.com/user-attachments/assets/72a7c46a-81e3-40a8-890e-838e236f8a5a" width="45%" />
</p>

---

## ✨ Características principales

* **⚡ Selector de gobernador avanzado  (Root):** Ajusta el comportamiento de la CPU en tiempo real mediante tres perfiles de energía dedicados:

* **🔴 Boost:** Activa el gobernador de alto rendimiento (*Performance*) para maximizar la velocidad del procesador durante tareas exigentes o juegos.

* **🟢 Normal:** Configura el gobernador equilibrado (*Interactive/Schedutil*) para optimizar la relación potencia-rendimiento en el uso diario.

* **🔵 Cool:** Fuerza un estado de ahorro de energía (*Powersave*) reduciendo las frecuencias para mitigar el sobrecalentamiento del dispositivo.

* **📈 Monitor de estado integrado:** Proporciona una visión general inmediata del modo activo y monitorización directa de las fluctuaciones térmicas al cambiar entre perfiles de hardware.

* **🛡️ Integración de superusuario:** Diseñado para funcionar de forma segura con gestores de permisos root modernos como Magisk y KernelSU.

 ---

## 🛠️ Arquitectura y pila técnica

* **Requisitos:** Se requiere acceso de superusuario (root) para manipular los nodos del kernel ubicados en `/sys/devices/system/cpu/`.

* **Seguridad:** Código de nivel de producción optimizado y protegido contra ingeniería inversa mediante técnicas avanzadas de ofuscación (**R8 / ProGuard**).

---

## 📄 Licencia

Copyright © 2026. Todos los derechos reservados.

Software de utilidad del sistema protegido por derechos de propiedad intelectual privados. Se prohíbe la copia o descompilación sin autorización previa.
