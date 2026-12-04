# Pizzeria-La-Toscana
Elvisjosue Lee Ponce Arias (2026-0367).

Descripcion:
Este programa de escritorio desarrollada en C# con Windows Forms para la gestión y cálculo automatizado de pedidos de la Pizzería La Toscana. El sistema permite registrar los datos del cliente, seleccionar el tamaño de la pizza, agregar ingredientes extra y definir la modalidad de entrega, calculando de forma precisa el subtotal, descuentos, recargos y el monto total a pagar. ponme esto un poco mas corto.<img width="1255" height="743" alt="Captura de pantalla 2026-12-03 220441" src="https://github.com/user-attachments/assets/b7bca639-5249-4204-8137-54f2875833d1" />


Datos de Entrada, Proceso y Salida:

1. Datos de Entrada.
Datos del cliente (grpCliente):
Nombre completo (txtNombre): Texto obligatorio.
eléfono (txtTelefono): Texto obligatorio.
Cantidad de pizzas (nudCantidad): Valor numérico entero entre 1 y 20.
Tamaño de la pizza (grpTamano - selección única):
Personal (rbPersonal): RD$ 250.00
Mediana (rbMediana): RD$ 450.00
Familiar (rbFamiliar): RD$ 700.00
Ingredientes extra por pizza (grpExtras - selección múltiple):
Queso extra (chkQueso): RD$ 80.00
Pepperoni (chkPepperoni): RD$ 100.00
Vegetales (chkVegetales): RD$ 60.00
Tipo de entrega (grpEntrega - selección única):
Para llevar (rbLlevar): 5 % de descuento sobre el subtotal.
A domicilio (rbDomicilio): Recargo fijo de RD$ 150.00.
En el local (rbLocal): Sin descuento ni recargo. 

2. Proceso.
Validación: Al presionar el botón Calcular (btnCalcular), el sistema comprueba que txtNombre y txtTelefono no estén vacíos, y que exista un tamaño y un tipo de entrega seleccionados. De faltar algún dato, muestra una alerta mediante MessageBox y detiene el cálculo.
Cálculo del Subtotal: Se suma el precio base del tamaño seleccionado más el valor de los ingredientes extra marcados, y el resultado se multiplica por la cantidad de pizzas:
"Subtotal"=("Precio Tamaño" +"Precio Extras" )×"Cantidad" 
Cálculo de Descuento y Recargo:
Si se elige Para llevar: "Descuento"="Subtotal"×0.05 y "Recargo"=0.
Si se elige A domicilio: "Descuento"=0 y "Recargo"=150.00.
Si se elige En el local: "Descuento"=0 y "Recargo"=0.
Cálculo del Total: Se aplica la fórmula final:
"Total"="Subtotal"-"Descuento"+"Recargo" 
3. Datos de Salida.
Los resultados se despliegan en el panel de resumen (pnlResumen) formateados a dos decimales:
Subtotal (lblSubtotal): Monto bruto del pedido (RD$ 0).
Descuento (lblDescuento): Rebaja aplicada según el tipo de entrega (RD$ 0).
Recargo (lblRecargo): Cargo adicional por envío a domicilio (RD$ 0).
Total a pagar (lblTotal): Monto final del pedido (TOTAL A PAGAR: RD$ 0). 

