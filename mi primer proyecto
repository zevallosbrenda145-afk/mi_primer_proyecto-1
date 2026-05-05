Funcion resultado <- sumar(a, b)
    resultado <- a + b
FinFuncion

Funcion resultado <- restar(a, b)
    resultado <- a - b
FinFuncion

Funcion resultado <- multiplicar(a, b)
    resultado <- a * b
FinFuncion

Funcion resultado <- dividir(a, b)
    Si b = 0 Entonces
        Escribir "Error: division por cero"
        resultado <- 0
    Sino
        resultado <- a / b
    FinSi
FinFuncion

Proceso CalculadoraFuncional
    Definir a, b Como Real
    Definir opcion Como Entero
    Definir resultado Como Real

    Escribir "Ingrese el primer numero:"
    Leer a
    Escribir "Ingrese el segundo numero:"
    Leer b

    Escribir "1. Sumar"
    Escribir "2. Restar"
    Escribir "3. Multiplicar"
    Escribir "4. Dividir"
    Leer opcion

    Segun opcion Hacer
        1:
            resultado <- sumar(a, b)
        2:
            resultado <- restar(a, b)
        3:
            resultado <- multiplicar(a, b)
        4:
            resultado <- dividir(a, b)
        De Otro Modo:
            Escribir "Opcion invalida"
            resultado <- 0
    FinSegun

    Escribir "Resultado: ", resultado
FinProceso
