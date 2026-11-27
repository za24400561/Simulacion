# Hands-on 7 - Sistema multiagente de simulación en JADE

Alumna: Alma Belén Villalobos Alvarado
Materia: Simulación - Dr. José Antonio Aviña Méndez

## Qué hace el programa

Es un sistema con 3 agentes en JADE que se mandan mensajes directamente entre ellos (ACLMessage con REQUEST e INFORM), sin usar el Directory Facilitator.

- **InterfaceAgent**: lee los datos del archivo `.properties` (o de una ventana si no hay archivo), decide qué enfoque usar y le manda los datos al agente correcto. Al final muestra el resultado.
- **PredictiveAgent**: hace regresión lineal simple, múltiple o polinomial. Imprime la ecuación y 5 predicciones.
- **StochasticAgent**: usa Monte Carlo Hit-or-Miss para estimar la energía total en Joules.

## Cómo decide el InterfaceAgent

- Si los datos traen X y Y, se los manda al PredictiveAgent.
- Si traen N y no traen Y, se los manda al StochasticAgent.

## Archivos de datos de ejemplo

- `datos_slr.properties` (regresión lineal simple)
- `datos_mlr.properties` (regresión lineal múltiple)
- `datos_pr.properties` (regresión polinomial)
- `datos_estocastico.properties` (Hit-or-Miss)

## Cómo compilar y ejecutar

Necesitas `jade.jar` en la misma carpeta. Desde cmd:

```
mkdir bin
javac -cp jade.jar -d bin *.java
java -cp jade.jar;bin jade.Boot -agents "PredictiveAgent:PredictiveAgent;StochasticAgent:StochasticAgent;InterfaceAgent:InterfaceAgent(datos_slr.properties)"
```

Para probar otro caso, cambia `datos_slr.properties` por alguno de los otros archivos de datos.

## Notas

- En el ejemplo de regresión múltiple con X1=1,2,3 y X2=10,20,30 las variables son colineales (X2 = 10 por X1), por eso no se puede ajustar y el agente avisa. Para ese caso se usa `grado=2` o los datos de `datos_mlr.properties`.
- La función de potencia del agente estocástico es una semionda senoidal que supuse, se puede cambiar en el método `potencia`.
