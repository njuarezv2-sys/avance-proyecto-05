# avance-proyecto-05
pilas, colas y ordenamientos
# Menú Cursos...
while True:
    print("\n--- MENÚ ---")
    print("1. Agregar curso a pila")
    print("2. Quitar curso de pila")
    print("3. Mostrar pila")
    print("4. Agregar curso a cola")
    print("5. Quitar curso de cola")
    print("6. Mostrar cola")
    print("7. Ordenar todos los cursos")
    print("8. Salir")

    op = input("Elija una opción: ")

    if op == "1": agregar_pila()
    elif op == "2": quitar_pila()
    elif op == "3": mostrar_pila()
    elif op == "4": agregar_cola()
    elif op == "5": quitar_cola()
    elif op == "6": mostrar_cola()
    elif op == "7": ordenar_cursos()
    elif op == "8":
        print("Saliendo del programa...")
        break
    else:
        print("Opción inválida.")



pila = []     # Ultimo en entrar primero en salir
cola = []     # Primero en entrar primero en salir

def agregar_pila():
    curso = input("Ingrese el nombre del curso a la pila: ")
    pila.append(curso)
    print("Curso agregado a la pila.")

def quitar_pila():
    if pila:
        print("Curso eliminado de la pila:", pila.pop())
    else:
        print("La pila está vacía.")

def mostrar_pila():
    print("Pila:", pila if pila else "Vacía")

def agregar_cola():
    curso = input("Ingrese el nombre del curso a la cola: ")
    cola.append(curso)
    print("Curso agregado a la cola.")

def quitar_cola():
    if cola:
        print("Curso eliminado de la cola:", cola.pop(0))
    else:
        print("La cola está vacía.")

def mostrar_cola():
    print("Cola:", cola if cola else "Vacía")

def ordenar_cursos():
    cursos = pila + cola
    if not cursos:
        print("No hay cursos para ordenar.")
    else:
        # Ordenamiento simple (burbuja)
        for i in range(len(cursos) - 1):
            for j in range(len(cursos) - 1 - i):
                if cursos[j] > cursos[j + 1]:
                    cursos[j], cursos[j + 1] = cursos[j + 1], cursos[j]
        print("Cursos ordenados:", cursos)

