# problema4_programa-python
Solución Problema 4 (Videoteca Digital) - Fase 5 Evaluación Final POA - UNAD.
# =============================================================================
# Nombre del estudiante: [MIGUEL ANDRES CORTES GUEVARA]
# Grupo: [994]
# Programa: [Problema 4: Una videoteca digital.]
# Código Fuente: autoría propia
# =============================================================================

def contar_titulos_destacados(catalogo, calificacion_minima, anio_limite):
    """
    Cuenta cuántos títulos en la matriz cumplen simultáneamente con:
    - Calificación mayor o igual al umbral definido.
    - Año de lanzamiento mayor o igual al año límite establecido.
    """
    contador = 0
    
    # Estructura repetitiva para recorrer cada fila (película) de la matriz
    for pelicula in catalogo:
        titulo = pelicula[0]
        anio = pelicula[1]
        calificacion = pelicula[2]
        genero = pelicula[3]
        
        # Estructura de control condicional (Lógica de negocio)
        if calificacion >= calificacion_minima and anio >= anio_limite:
            contador += 1
            
    return contador


def mostrar_catalogo(catalogo):
    """Muestra de forma ordenada los títulos almacenados en la matriz."""
    print("\n--- CATÁLOGO DE LA VIDEOTECA DIGITAL ---")
    print(f"{'Título':<28} | {'Año':<6} | {'Calif.':<6} | {'Género'}")
    print("-" * 60)
    for fila in catalogo:
        print(f"{fila[0]:<28} | {fila[1]:<6} | {fila[2]:<6} | {fila[3]}")
    print("-" * 60)


def main():
    # Matriz con al menos 7 títulos: [Título, Año de lanzamiento, Calificación (1 a 10), Género]
    videoteca = [
        ["Dune: Parte Dos", 2024, 8.8, "Ciencia Ficción"],
        ["Oppenheimer", 2023, 8.5, "Drama Histórico"],
        ["Interestelar", 2014, 9.0, "Ciencia Ficción"],
        ["Spider-Man: Across", 2023, 8.7, "Animación"],
        ["El Padrino", 1972, 9.2, "Crimen"],
        ["Intensa-Mente 2", 2024, 7.9, "Animación"],
        ["Mad Max: Furia", 2015, 8.1, "Acción"],
        ["Batman: El Caballero", 2008, 9.1, "Acción"]
    ]

    # Mostrar catálogo inicial
    mostrar_catalogo(videoteca)

    # Definición de criterios (puedes dejarlos fijos o pedirlos al usuario)
    try:
        umbral_calificacion = float(input("\nIngrese la calificación mínima (1 a 10): "))
        anio_corte = int(input("Ingrese el año límite de lanzamiento: "))

        if 1 <= umbral_calificacion <= 10:
            # Llamado a la función modular
            total_cumplen = contar_titulos_destacados(videoteca, umbral_calificacion, anio_corte)

            # Salida de resultados
            print("\n--- RESULTADO DE LA BÚSQUEDA ---")
            print(f"Criterios: Calificación >= {umbral_calificacion} y Año >= {anio_corte}")
            print(f"Número total de títulos que cumplen con ambos criterios: {total_cumplen}")
        else:
            print("Error: La calificación debe estar entre 1 y 10.")
            
    except ValueError:
        print("Error: Por favor ingrese valores numéricos válidos.")


# Punto de entrada del programa
if __name__ == "__main__":
    main()
