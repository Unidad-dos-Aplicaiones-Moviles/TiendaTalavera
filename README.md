# Talavera Dolores: tienda móvil completa

**Catálogo · Carrito · Pagos · Perfil de usuario · "Ver en tu espacio" con realidad aumentada**

Desarrollo Móvil Integral · UTNG — Prof. Anastacio Rodríguez García

![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B?logo=flutter) ![Pruebas](https://img.shields.io/badge/pruebas-52-brightgreen) ![TDD](https://img.shields.io/badge/metodolog%C3%ADa-TDD-blueviolet)

## 📘 Manual paso a paso

Todas las instrucciones están en **[Manual_TiendaTalavera.pdf](./Manual_TiendaTalavera.pdf)** (86 páginas).


##  Pruebas

| Archivo | Pruebas |
|---|---:|
| `test/dominio_test.dart` | 24 |
| `test/estado_test.dart` | 4 |
| `test/pantallas_test.dart` | 2 |
| `test/servicios_test.dart` | 22 |
| **Total** | **52** |

## 📸 Capturas de las pruebas (ciclo rojo → verde)

🔴 **Rojo**: se escribe la prueba y falla. 🟢 **Verde**: se escribe el mínimo código y pasa.

### Inicio

**🔴 Rojo** — `test/dominio_test.dart`

![🔴 Rojo test/dominio_test.dart](./img/01_rojo_dominio_test.png)

**🟢 Verde** — `lib/dominio/producto.dart`

![🟢 Verde lib/dominio/producto.dart](./img/02_verde_producto.png)

**🟢 Verde** — `lib/dominio/excepciones.dart`

![🟢 Verde lib/dominio/excepciones.dart](./img/03_verde_excepciones.png)

**🔴 Rojo** — `lib/dominio/carrito.dart`

![🔴 Rojo lib/dominio/carrito.dart](./img/04_rojo_carrito.png)

**🔴 Rojo** — `lib/dominio/carrito.dart`

![🔴 Rojo lib/dominio/carrito.dart](./img/05_rojo_carrito.png)

**🔴 Rojo** — `lib/dominio/validadores.dart`

![🔴 Rojo lib/dominio/validadores.dart](./img/06_rojo_validadores.png)

**🔴 Rojo** — `lib/dominio/direccion.dart`

![🔴 Rojo lib/dominio/direccion.dart](./img/07_rojo_direccion.png)

**🔴 Rojo** — `lib/dominio/usuario.dart`

![🔴 Rojo lib/dominio/usuario.dart](./img/08_rojo_usuario.png)

**🔴 Rojo** — `lib/dominio/orden.dart`

![🔴 Rojo lib/dominio/orden.dart](./img/09_rojo_orden.png)

**🔴 Rojo** — `lib/dominio/tarjeta.dart`

![🔴 Rojo lib/dominio/tarjeta.dart](./img/10_rojo_tarjeta.png)

**🔴 Rojo** — `lib/dominio/tarjeta.dart`

![🔴 Rojo lib/dominio/tarjeta.dart](./img/11_rojo_tarjeta.png)

**🔴 Rojo** — `lib/dominio/contratos.dart`

![🔴 Rojo lib/dominio/contratos.dart](./img/12_rojo_contratos.png)

**🔴 Rojo** — `test/servicios_test.dart`

![🔴 Rojo test/servicios_test.dart](./img/13_rojo_servicios_test.png)

**🔴 Rojo** — `lib/datos/pasarela_simulada.dart`

![🔴 Rojo lib/datos/pasarela_simulada.dart](./img/14_rojo_pasarela_simulada.png)

### 3. Cobrar (pasarela, con clave de idempotencia).

**📷** — `lib/dominio/servicio_checkout.dart`

![📷 lib/dominio/servicio_checkout.dart](./img/15_captura_servicio_checkout.png)

**📷** — `lib/dominio/servicio_checkout.dart`

![📷 lib/dominio/servicio_checkout.dart](./img/16_captura_servicio_checkout.png)

**📷** — `lib/dominio/servicio_checkout.dart`

![📷 lib/dominio/servicio_checkout.dart](./img/17_captura_servicio_checkout.png)

**📷** — `lib/dominio/bloqueo_intentos.dart`

![📷 lib/dominio/bloqueo_intentos.dart](./img/18_captura_bloqueo_intentos.png)

**📷** — `lib/datos/auth_simulada.dart`

![📷 lib/datos/auth_simulada.dart](./img/19_captura_auth_simulada.png)

**📷** — `lib/datos/auth_simulada.dart`

![📷 lib/datos/auth_simulada.dart](./img/20_captura_auth_simulada.png)

**📷** — `lib/datos/auth_simulada.dart`

![📷 lib/datos/auth_simulada.dart](./img/21_captura_auth_simulada.png)

**📷** — `lib/datos/auth_simulada.dart`

![📷 lib/datos/auth_simulada.dart](./img/22_captura_auth_simulada.png)

**📷** — `test/servicios_test.dart`

![📷 test/servicios_test.dart](./img/23_captura_servicios_test.png)

**📷** — `lib/estado/catalogo_vm.dart`

![📷 lib/estado/catalogo_vm.dart](./img/24_captura_catalogo_vm.png)

**📷** — `lib/estado/carrito_vm.dart`

![📷 lib/estado/carrito_vm.dart](./img/25_captura_carrito_vm.png)

**📷** — `lib/estado/sesion_vm.dart`

![📷 lib/estado/sesion_vm.dart](./img/26_captura_sesion_vm.png)

**📷** — `lib/estado/checkout_vm.dart`

![📷 lib/estado/checkout_vm.dart](./img/27_captura_checkout_vm.png)

**📷** — `lib/dependencias.dart`

![📷 lib/dependencias.dart](./img/28_captura_dependencias.png)

**📷** — `lib/dependencias.dart`

![📷 lib/dependencias.dart](./img/29_captura_dependencias.png)

**📷** — `lib/main.dart`

![📷 lib/main.dart](./img/30_captura_main.png)

**📷** — `lib/main.dart`

![📷 lib/main.dart](./img/31_captura_main.png)

**📷** — `test/pantallas_test.dart`

![📷 test/pantallas_test.dart](./img/32_captura_pantallas_test.png)

**📷** — `test/pantallas_test.dart`

![📷 test/pantallas_test.dart](./img/33_captura_pantallas_test.png)

**📷** — `test/pantallas_test.dart`

![📷 test/pantallas_test.dart](./img/34_captura_pantallas_test.png)

**📷** — `test/pantallas_test.dart`

![📷 test/pantallas_test.dart](./img/35_captura_pantallas_test.png)

**📷** — `test/pantallas_test.dart`

![📷 test/pantallas_test.dart](./img/36_captura_pantallas_test.png)
