Welcome to the sistema-checklist wiki!

#Ejemplo de Uso
A continuación, se presenta un ejemplo básico de cómo utilizar el sistema de lista de tareas:

``if __name__ == "__main__":
    lista_tareas = ListaTareas()

    # Crear algunas tareas
    tarea1 = Tarea("Hacer ejercicio", "Correr durante 30 minutos")
    tarea2 = Tarea("Comprar comida", "Ir al supermercado")
    tarea3 = Tarea("Estudiar para el examen", "Repasar los apuntes", prioridad=2)

    # Agregar tareas a la lista
    lista_tareas.agregar_tarea(tarea1)
    lista_tareas.agregar_tarea(tarea2)
    lista_tareas.agregar_tarea(tarea3)

    # Marcar una tarea como completada
    lista_tareas.marcar_completada(0)

    # Mostrar tareas pendientes
    print("Tareas pendientes:")
    lista_tareas.mostrar_tareas_pendientes()

    # Filtrar tareas por prioridad
    print("\nTareas con prioridad alta:")
    lista_tareas.filtrar_por_prioridad(2)``

