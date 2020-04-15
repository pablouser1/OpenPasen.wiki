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