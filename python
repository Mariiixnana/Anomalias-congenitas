def main():
    # 1. INICIALIZACIÓN DE VARIABLES
    # En Python las variables se crean directamente al asignarles un valor.
    puntajeRiesgo = 0.0  # Acumulador del porcentaje de riesgo

    # CONFIGURACIÓN DE LA CONSOLA 
    print("SISTEMA EXPERTO: EVALUADOR DE RIESGO PRENATAL DE ANOMALÍAS CONGÉNITAS")
    print("               Computacion Cientifica - UNMSM              ")
    print("Por favor, ingrese los datos clinicos solicitados.\n")

    # 2. CAPTURA DE DATOS Y ENTRADA POR CONSOLA
    edadMadre = int(input("-> Ingrese la edad de la madre (en años): "))
    imcMaterno = int(input("-> Ingrese el Indice de Masa Corporal (IMC) materno: "))
    nivelPappa = float(input("-> Ingrese el nivel de proteina PAPP-A (en MoM): "))
    
    tieneAntecedentes = int(input("-> ¿Existen antecedentes familiares directos de ANOMALÍAS CONGÉNITAS? (1 = Si / 0 = No): "))
    expTeratogenos = int(input("-> ¿Hubo exposicion a teratogenos (quimicos/radiacion)? (1 = Si / 0 = No): "))
    tomaAcidoFolico = int(input("-> ¿Consumio acido folico de forma preventiva? (1 = Si / 0 = No): "))
    tieneInfeccionTorch = int(input("-> ¿Presenta infeccion activa del perfil TORCH? (1 = Si / 0 = No): "))

    # 3. APLICACIÓN DE LA LÓGICA MATEMÁTICA Y REGLAS CLÍNICAS
    
    # Regla 1: Edad Materna y Estado Metabólico
    if edadMadre >= 35:
        puntajeRiesgo += 25.0  # Alto impacto clínico según OMS
    elif edadMadre >= 30:
        puntajeRiesgo += 10.0
    
    if imcMaterno >= 30:
        puntajeRiesgo += 10.0  # Ponderación por obesidad pregestacional (FIGO)

    # Regla 2: Tamizaje Bioquímico y Perfil Infeccioso
    if nivelPappa < 0.4:
        puntajeRiesgo += 25.0  # Marcador bioquímico de alta relevancia
    
    if tieneInfeccionTorch == 1:
        puntajeRiesgo += 15.0  # Riesgo por patógenos biológicos (SEGO)

    # Regla 3: Antecedentes Familiares y Vulnerabilidad Genética
    if tieneAntecedentes == 1:
        puntajeRiesgo += 20.0  # Multiplicador de riesgo basal (AEP)

    # Regla 4: Factores Ambientales y Cuidado Preventivo
    if expTeratogenos == 1:
        puntajeRiesgo += 15.0  # Exposición en etapa de organogénesis (OPS)
    
    if tomaAcidoFolico == 0:
        puntajeRiesgo += 10.0  # Factor de riesgo por ausencia de suplemento (CDC)

    # Ajuste matemático para asegurar el límite del porcentaje (Máximo 100%)
    if puntajeRiesgo > 100.0:
        puntajeRiesgo = 100.0

    # 4. DESPLIEGUE DEL REPORTE CLÍNICO FINAL
    print("\n---------------------------------------------------------")
    print("            REPORTE DE EVALUACION PRENATAL               ")
    print("---------------------------------------------------------")
    print(f"Indice de Riesgo Estimado: {puntajeRiesgo}%")
    print("---------------------------------------------------------")
    print("Clasificacion Clinica: ", end="")

    # Condicionales finales para el diagnóstico del sistema experto
    if puntajeRiesgo >= 65.0:
        print("RIESGO CRITICO / ELEVADO.")
        print("Accion: Se sugiere interconsulta urgente con Genetica Medica.")
    elif puntajeRiesgo >= 35.0:
        print("RIESGO MODERADO.")
        print("Accion: Se recomienda seguimiento ecografico detallado.")
    else:
        print("RIESGO BASAL ESTANDAR.")
        print("Accion: Continuar con los controles prenatales de rutina.")
        
    print("---------------------------------------------------------")

# Ejecución del programa
if __name__ == "__main__":
    main()
