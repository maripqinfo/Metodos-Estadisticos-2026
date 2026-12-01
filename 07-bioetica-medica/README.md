# Bioética médica

## Manejo responsable de los datos de salud

En el curso de Sistematización y Métodos Estadísticos, el Grupo 08 trabajó con un conjunto de datos sobre COVID-19 y diabetes. Al organizar el análisis en GitHub, nos corresponde proteger la confidencialidad de los registros y comunicar los resultados con cuidado.

### Privacidad y acceso

Antes de compartir una base de salud, debemos verificar su origen y las condiciones de uso. Los archivos compartidos deben excluir nombres, números de historia clínica y otros datos que permitan identificar a una persona. El repositorio privado limita quién puede acceder, y las condiciones de uso de la base determinan si podemos compartirla.

### Qué podemos compartir

Podemos documentar el código de R, los pasos del análisis y los resultados agrupados, como tablas, gráficos y medianas. Antes de compartir un informe generado con Quarto, debemos revisar que sus tablas y capturas no expongan registros individuales. Si otro grupo quiere adaptar el análisis a su tema, puede reutilizar el código con su propia base o con datos simulados.

### Interpretación responsable

Al comparar los días de hospitalización entre los grupos, debemos indicar cuántos registros se analizaron y cómo se trataron los datos faltantes. Si observamos una diferencia, la describiremos en el contexto de la base del curso. Una comparación descriptiva por sí sola no permite afirmar que la diabetes causó esa diferencia.

### Reflexión final

Podemos hacer que nuestro análisis sea reproducible al explicar cómo se obtuvieron los resultados y permitir que otra persona ejecute el código con datos que tenga autorización para usar. Así facilitamos la revisión del trabajo y protegemos la información de salud.
