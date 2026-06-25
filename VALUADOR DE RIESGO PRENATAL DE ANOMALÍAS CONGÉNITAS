#include <iostream>
#include <string>

using namespace std;

int main() {
    // 1. DECLARACIÓN DE VARIABLES
    int edadMadre;
    int imcMaterno;
    double nivelPappa;
    int tieneAntecedentes;       // 1 = Sí, 0 = No
    int expTeratogenos;          // 1 = Sí, 0 = No
    int tomaAcidoFolico;         // 1 = Sí, 0 = No
    int tieneInfeccionTorch;     // 1 = Sí, 0 = No
    
    double puntajeRiesgo = 0.0;  // Acumulador del porcentaje de riesgo

    // CONFIGURACIÓN DE LA CONSOLA 
    
    cout << "SISTEMA EXPERTO: EVALUADOR DE RIESGO PRENATAL DE ANOMALÍAS CONGÉNITAS" << endl;
    cout << "             Computacion Cientifica - UNMSM              " << endl;

    cout << "Por favor, ingrese los datos clinicos solicitados.\n" << endl;

    // 2. CAPTURA DE DATOS Y ENTRADA POR CONSOLA
    cout << "-> Ingrese la edad de la madre (en años): ";
    cin >> edadMadre;

    cout << "-> Ingrese el Indice de Masa Corporal (IMC) materno: ";
    cin >> imcMaterno;

    cout << "-> Ingrese el nivel de proteina PAPP-A (en MoM): ";
    cin >> nivelPappa;

    cout << "-> ¿Existen antecedentes familiares directos de ANOMALÍAS CONGÉNITAS? (1 = Si / 0 = No): ";
    cin >> tieneAntecedentes;

    cout << "-> ¿Hubo exposicion a teratogenos (quimicos/radiacion)? (1 = Si / 0 = No): ";
    cin >> expTeratogenos;

    cout << "-> ¿Consumio acido folico de forma preventiva? (1 = Si / 0 = No): ";
    cin >> tomaAcidoFolico;

    cout << "-> ¿Presenta infeccion activa del perfil TORCH? (1 = Si / 0 = No): ";
    cin >> tieneInfeccionTorch;

    // 3. APLICACIÓN DE LA LÓGICA MATEMÁTICA Y REGLAS CLÍNICAS
    
    // Regla 1: Edad Materna y Estado Metabólico
    if (edadMadre >= 35) {
        puntajeRiesgo += 25.0; // Alto impacto clínico según OMS
    } else if (edadMadre >= 30) {
        puntajeRiesgo += 10.0;
    }
    
    if (imcMaterno >= 30) {
        puntajeRiesgo += 10.0; // Ponderación por obesidad pregestacional (FIGO)
    }

    // Regla 2: Tamizaje Bioquímico y Perfil Infeccioso
    if (nivelPappa < 0.4) {
        puntajeRiesgo += 25.0; // Marcador bioquímico de alta relevancia
    }
    
    if (tieneInfeccionTorch == 1) {
        puntajeRiesgo += 15.0; // Riesgo por patógenos biológicos (SEGO)
    }

    // Regla 3: Antecedentes Familiares y Vulnerabilidad Genética
    if (tieneAntecedentes == 1) {
        puntajeRiesgo += 20.0; // Multiplicador de riesgo basal (AEP)
    }

    // Regla 4: Factores Ambientales y Cuidado Preventivo
    if (expTeratogenos == 1) {
        puntajeRiesgo += 15.0; // Exposición en etapa de organogénesis (OPS)
    }
    
    if (tomaAcidoFolico == 0) {
        puntajeRiesgo += 10.0; // Factor de riesgo por ausencia de suplemento (CDC)
    }

    // Ajuste matemático para asegurar el límite del porcentaje (Máximo 100%)
    if (puntajeRiesgo > 100.0) {
        puntajeRiesgo = 100.0;
    }

    // 4. DESPLIEGUE DEL REPORTE CLÍNICO FINAL
    cout << "\n=========================================================" << endl;
    cout << "            REPORTE DE EVALUACION PRENATAL               " << endl;
    cout << "=========================================================" << endl;
    cout << "Indice de Riesgo Estimado: " << puntajeRiesgo << "%" << endl;
    cout << "---------------------------------------------------------" << endl;
    cout << "Clasificacion Clinica: ";

    // Condicionales finales para el diagnóstico del sistema experto
    if (puntajeRiesgo >= 65.0) {
        cout << "RIESGO CRITICO / ELEVADO." << endl;
        cout << "Accion: Se sugiere interconsulta urgente con Genetica Medica." << endl;
    } else if (puntajeRiesgo >= 35.0) {
        cout << "RIESGO MODERADO." << endl;
        cout << "Accion: Se recomienda seguimiento ecografico detallado." << endl;
    } else {
        cout << "RIESGO BASAL ESTANDAR." << endl;
        cout << "Accion: Continuar con los controles prenatales de rutina." << endl;
    }
    cout << "=========================================================" << endl;

    return 0;
}
