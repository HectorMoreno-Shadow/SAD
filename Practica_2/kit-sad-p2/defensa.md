# Defensa · Variante 1
## Paso 1 · La avería
- Pruebas que se pusieron en rojo: A3, A3b, A5b
- Qué miré para encontrarla (orden y lo que vi): Miré nftables.conf el bloque forward
- Qué estaba mal y por qué rompía esas pruebas: Solo esta puesto el puerto 80 y 443
- Cómo lo arreglé: Añadiendo el puerto 22
## Paso 2 · El cambio
- La regla que he puesto o cambiado (cópiala): iifname $VPN oifname $DMZ ip saddr $COMERCIAL ip daddr $TIENDA tcp dport 443 accept comment "Defensa"
- En qué tabla y cadena, y por qué ahí:
- Lo que sale en la comprobación: Sale -> Tienda online de Bodegas Atlantico · producto
- Pruebas del comprobador que cambian, y por qué: En este caso cambiaria la regla B3 pero yo he añadido una nueva regla, no la he modificado (la regla B3 que permite al comercial adminsitrar por ssh la tienda)