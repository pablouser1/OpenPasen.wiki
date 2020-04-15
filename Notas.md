Con esta(s) request(s) conseguiremos la nota del usuario a partir de la evaluación deseada.

Antes de conseguir las notas, es necesario conseguir la variable X_CONVCENTRO. Esta la podremos encontrar usando la siguiente request.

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
      "X_CONVCENTRO": INT,
      "D_CONVOCATORIA": "1º Evaluación",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": INT,
      "D_CONVOCATORIA": "2º Evaluación",
      "F_FECINICON": "FECHA",
      "F_FECFINCON": "FECHA",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": INT,
      "D_CONVOCATORIA": "3º Evaluación",
      "F_FECINICON": "16\/04\/2020",
      "F_FECFINCON": "30\/06\/2020",
      "FINAL": "BOOL",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": INT,
      "D_CONVOCATORIA": "Ordinaria",
      "F_FECINICON": "01\/06\/2020",
      "F_FECFINCON": "30\/06\/2020",
      "FINAL": "S",
      "L_ACTIVA": "BOOL"
    },
    {
      "X_CONVCENTRO": INT,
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

WIP