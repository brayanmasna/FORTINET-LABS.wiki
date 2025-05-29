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

13. Ahora crearemos nueva politica y le damos okey

![image](https://github.com/user-attachments/assets/e5503a51-087c-4e26-a846-a8509a9123be)

14. Validamos desde nuestro Windos XP salida a internet 

![image](https://github.com/user-attachments/assets/832a16ea-42ba-44f9-be9f-c189458a97fe)






# El siguiente tema es performance SLA

1. La finalidad del performance del SLA es indentificar si el ISP 1 es mas saludable que el ISP 2 basado en paccket loss latency jitter

![image](https://github.com/user-attachments/assets/2d20dcb5-11c7-4876-8f2a-1ba76acb3501)

2. Vamos a utilizar AWS

![image](https://github.com/user-attachments/assets/df5fe5a6-074a-4335-8282-5a8566e7f8fb)

![image](https://github.com/user-attachments/assets/3211f1ca-5e3a-40eb-a27f-19de35ee9a07)

3. Podemos ver que esta traficando  y  variando por cada ISP  ademas el grafico lo luestra

![image](https://github.com/user-attachments/assets/bed6939e-60b5-4348-bcc0-3a6301f1fc06)

![image](https://github.com/user-attachments/assets/ea0c9a5b-b2f9-4bb6-861f-42d46d13f6be)

4.  Ahora si aumentamos la latencia en el ISP puerto vemos que a caido 

![image](https://github.com/user-attachments/assets/aa679464-1746-4bee-9bfd-26fd989fb992)

5. Podemos ver que la ruta preferida es el port 1

![image](https://github.com/user-attachments/assets/4de994a4-49ab-47e3-ada3-6a8b6a203072)


# Tema SDWAN RULES

1. Crearemos uno nuevo en SDWAN RULES

![image](https://github.com/user-attachments/assets/6a7030db-8235-4b98-81e2-0a765973aee6)

2. Creamos nuestra rul ,la finalidad es crear por que cierto puerto del sdwan queremos sacar trafico

![image](https://github.com/user-attachments/assets/e3758e12-e445-4e65-93d6-708cc4c80fb1)


3. Aqui es otro metodo uno de los 4 de rules sdwan,tiene mas permisos asocias mas interfaces 

![image](https://github.com/user-attachments/assets/6914278e-0a39-4626-aaad-353705ac84d4)

4. Vemos que nos a seleccionado el puerto 1  ya que el tiene mejor latencia, si aumenta la latencia cambiara automaticamente al puerto 2

![image](https://github.com/user-attachments/assets/9a045989-4d7d-4bd4-ad48-6268d61cdda9)

![image](https://github.com/user-attachments/assets/38967b67-1432-4d4c-b452-d04af3c31dd2)

5. Para los 2 valores restantes SLA sis queremos usar tenemos que activarlo

![image](https://github.com/user-attachments/assets/b1bc6d5f-e399-4aae-9cd8-24f37ee11981)

6. Lo activamos con SLA Target y le damos ok

![image](https://github.com/user-attachments/assets/ca18ccef-86ff-464c-8fba-89a12f486d7f)

7. Vemos que ahora la letencia se puso rojo 

![image](https://github.com/user-attachments/assets/ee4f145b-e6d1-41f4-ac25-7cdabd497c07)


8. Sale color rojo  por que el maximo SLA de latencia era 5 

9. Ahora regresamos a SDWAN RULES

![image](https://github.com/user-attachments/assets/c520e918-0892-4b87-adc6-b374cbad9548)


10. Seleccionamos el Lowes cost SLA y requerid SLA target 

![image](https://github.com/user-attachments/assets/da08a2bc-7f89-42df-8435-2fdadd9f979c)

11. cunado la latencia esta dentro del rango y em ambos estan iguales , entonces se va a mirar el costo si ambos ISP tienen mismo costo se va a a la prioridad, desepanta  con el orden descendente cuando trabajomos con wl low scot 

![image](https://github.com/user-attachments/assets/dfd90ec2-dd6a-4e40-bb07-cec6742029ba)

12. Si trabajamos en maximize bandwith : lo unico que le importa es que ambos puertos cumplan con el SLA pactado

![image](https://github.com/user-attachments/assets/937be72e-c0c3-47ed-86ab-14323b5bc6de)

























