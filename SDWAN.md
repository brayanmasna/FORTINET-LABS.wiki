# crearemos SDWAN
 primero debemos limpiar las interfaces,podemos ir a la parte de ref en el port 1 hay 2 ref debemos eliminar dar click y luego delete como la imagen

![image](https://github.com/user-attachments/assets/b4157ae5-096c-4f9d-9bab-eabca15eb87f)

![image](https://github.com/user-attachments/assets/50480e0c-ccee-426b-97ea-430452fad1e2)





# Ahora si el paso a paso para crear SDWAN en fortigate

   * ZDWAN ZONES : son las interfaces de SDWAN
   * SDWAN RULES : son la reglas
   * performacne sla: contra que servidores externos internos medimos las salud de vinculos.


1. Creamos 

![image](https://github.com/user-attachments/assets/8a1ca001-daaf-459b-bf5b-151db11cb7e7)

2. Luego le colocamos un nombre y le damos okey para q se guarde

![image](https://github.com/user-attachments/assets/809c8c7e-f98f-4354-9e84-3dae0a66e5a4)

3. Entramos nuevamente en la SDWAN creada y creamos en interface members

![image](https://github.com/user-attachments/assets/9a580501-1ac4-4ff6-b9e3-0bc3a67db7c4)

4. Luego conifugramos el new member SDWAN

![image](https://github.com/user-attachments/assets/1f119345-cbc4-4cec-b78b-5acd9cf0fdef)

5. Hacemos lo mismo para nuestro segundo miembro

![image](https://github.com/user-attachments/assets/a8c87a4d-9bfc-4d46-b4b3-8ee68fa4bbdb)

6. Marcamos esos 2 members creados y damos okey

![image](https://github.com/user-attachments/assets/355d2cae-187f-4a04-ad81-8a264fce230e)


7. Aqui podemos ver que ya esta creado 

![image](https://github.com/user-attachments/assets/19030798-d3fd-4114-8a18-091ec4946c2a)


8. Ahora volveremos a crear las rutas estaticas y las politicas que le permita navegar al windows XP y desde el forti validamos salida a internet 

![image](https://github.com/user-attachments/assets/ea8215d0-c69a-42ee-b2a7-61ae65d3e1b6)

![image](https://github.com/user-attachments/assets/8b4fb0fb-b8f2-43c0-8e50-50be7641f72e)

9. Si regresamos a SDWAN podemos ver que estamos saliendo por el puerto 1 

![image](https://github.com/user-attachments/assets/57d6f95b-1299-4867-9239-6846f96008dd)

10. La cantidad de volumen por  el puerto 2, si queremos modificar tendriamos que ir a SDWAN RUles.

![image](https://github.com/user-attachments/assets/7df2f6c1-48e5-4109-b4b8-01316d0285a6)

11. Si hacemos click podemos hacer cambio en el balanceo de carga

![image](https://github.com/user-attachments/assets/49be25df-2d34-4a3e-8123-e8c733e1c089)

12. Para iniciar vamos hacer  ok en Source destination IP por ahora

![image](https://github.com/user-attachments/assets/a24d6b8d-25b9-4460-9725-3826c1afe55e)

13. 






























