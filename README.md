# Matriz de inventario
# [Código, Nombre del artículo, Stock actual, Stock mínimo]

inventario = [
    [1, "Cuaderno", 12, 20],
    [2, "Lapicero", 30, 25],
    [3, "Borrador", 4, 10],
    [4, "Regla", 8, 8],
    [5, "Tijeras", 2, 6]
]

# Función para calcular pedido
def calcular_pedido(stock_actual, stock_minimo):

    if stock_actual < stock_minimo:
        pedido = stock_minimo - stock_actual
    else:
        pedido = 0

    return pedido


# Encabezado
print("Lista de pedidos")



# Recorrer el inventario
for articulo in inventario:

    codigo = articulo[0]
    nombre = articulo[1]
    stock_actual = articulo[2]
    stock_minimo = articulo[3]

    cantidad = calcular_pedido(stock_actual, stock_minimo)

    print("Código:", codigo)
    print("Artículo:", nombre)
    print("Stock actual:", stock_actual)
    print("Stock mínimo:", stock_minimo)
    print("Cantidad a solicitar:", cantidad)
    print("---------------------------------")
