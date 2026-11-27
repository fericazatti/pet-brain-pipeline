# pet-brain-pipeline

Código del pipeline de la tesis de Maestría en Física Médica (Instituto Balseiro)
«Construcción de una base de datos normativa de metabolismo cerebral con PET-FDG a partir de
estudios oncológicos de cuerpo entero», desarrollada en la Fundación INTECNUS.

El pipeline toma estudios PET/TC de cuerpo entero con FDG, extrae la serie de cabeza, la
normaliza al espacio MNI y construye una referencia normativa cerebral contra la que se
compara cada estudio individual.

## Herramientas

El pipeline está escrito en Python y se apoya en:

- SPM25, a través de `spm-python` 25.1.2.post2, con el MATLAB Runtime R2025b;
- ANTs, a través de ANTsPy;
- SimpleITK, para la lectura de imágenes;
- nilearn, para los atlas.

## Estado

El código se está incorporando a este repositorio. Las imágenes y los datos clínicos de los
pacientes no se publican.

## Contacto

Fernando Icazatti — fernando.icazatti@ib.edu.ar
