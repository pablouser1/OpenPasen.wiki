La mayoría de las funciones de iPasen necesitan de variables obtenibles a partir de esta request:
* Subdirectorio: /infoSesion
* Tipo de request: GET
* Content Type: application/json
* Body/query: Ninguna

Esta request generará una respuesta como esta, INT tendrá un valor numérico y STRING un valor con texto.
```json
{
  "ESTADO": {
    "CODIGO": "C"
  },
  "RESULTADO": [
    {
      "USUARIO": "STRING",
      "C_PERFIL": "ALU",
      "D_PERFIL": "Alumno\/a",
      "MATRICULAS": [
        {
          "X_MATRICULA": "INT",
          "X_UNIDAD": "INT",
          "X_OFERTAMATRIC": "INT",
          "X_CENTRO": "INT",
          "X_ETAPA": "INT",
          "DENOMINACION": "STRING",
          "UNIDAD": "STRING",
          "CURSO": "STRING",
          "TUTOR": "STRING",
          "L_AUTREC": "N"
        }
      ],
      "HIJOS": []
    }
  ]
}
```
****
Ahora iré explicando qué es cada valor:

* X_MATRICULA: INT, exclusiva de cada usuario, sirve para conseguir información exclusiva del usuario en cuestión, como sus notas por ejemplo.

* X_UNIDAD: INT, no utilizada aún en OpenPasen. Probablemente puedas conseguir información referente a tu grupo (4ºC, 1ºBACH A...).

* X_OFERTAMATRIC: INT. Uso desconocido.

* X_CENTRO: INT, exclusiva de cada centro educativo, con ella consigues información referente al centro.

* X_ETAPA: INT. Uso desconocido.

***
Otra request bastante importante es la getConvocatorias, con esto podremos conseguir información posteriormente del usuario dependiendo de la evaluación (notas, actividades evaluables...)

* Subdirectorio: /getConvocatorias
* Tipo de request: POST
* Content Type: application/x-www-form-urlencoded
* Body/query: X_MATRICULA=**INT**

Obtendremos la siguiente respuesta: (Nota: BOOL = Y o N)
```json
{
  "ESTADO": {
    "CODIGO": "C"
  },
  "RESULTADO": [
    {
      "X_CONVCENTRO": "INT",
      "D_CONVOCATORIA": "1º Evaluación",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": "INT",
      "D_CONVOCATORIA": "2º Evaluación",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": "INT",
      "D_CONVOCATORIA": "3º Evaluación",
      "F_FECINICON": "16\/04\/2020",
      "F_FECFINCON": "30\/06\/2020",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": "INT",
      "D_CONVOCATORIA": "Ordinaria",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "S",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": "INT",
      "D_CONVOCATORIA": "Extraordinaria",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "S",
      "L_ACTIVA": "BOOL"
    }
  ]
}
```
* X_CONVCENTRO: El valor que estamos buscando, depende de cada evaluación.
* D_CONVOCATORIA: Convocatoria
* F_FECINICON: Inicio de la evaluación
* F_FECFINCON: Final de la evaluación
* FINAL: Comprueba si es la evaluación final
* L_ACTIVA: Boolean, comprueba si esa es la evaluación actual.

***