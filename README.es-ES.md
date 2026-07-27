<a name="readme-top"></a>


<!-- PROJECT SHIELDS -->
[![Contributors][contributors-shield]][contributors-url]
[![Forks][forks-shield]][forks-url]
[![Stargazers][stars-shield]][stars-url]
[![Issues][issues-shield]][issues-url]
[![LinkedIn][linkedin-shield]][linkedin-url]


<!-- PROJECT LOGO -->
<br />
<div align="center">

  <a href="https://github.com/ahmed-alllam/BrainLens">
    <img src="https://i.imgur.com/ubDbZiy.png" alt="fmri" width="500">
  </a>

<h3 align="center">BrainLens: Reconstrucción de Imágenes a partir de resonancias magnéticas funcionales (fMRI) del cerebro utilizando Modelos de Difusión</h3>

  <p align="center">
<!--     <a href="https://github.com/ahmed-alllam/BrainLens">View Demo</a> -->
<!--     · -->
    <a href="https://github.com/ahmed-alllam/BrainLens/issues">Reportar Error</a>
    ·
    <a href="https://github.com/ahmed-alllam/BrainLens/issues">Solicitar Funcionalidad</a>
  </p>
</div>


<!-- ABOUT THE PROJECT -->


## Sobre el Proyecto

Este proyecto tiene como objetivo reconstruir imágenes visuales a partir de datos de fMRI cerebral utilizando modelos de difusión. El proyecto está inspirado en el artículo [Reconstructing the Mind's Eye: fMRI-to-Image with Contrastive Learning and Diffusion Priors](https://arxiv.org/abs/2305.18274).

La idea básica del proyecto es entrenar un modelo para reconstruir imágenes a partir de datos de fMRI. El modelo se divide en dos tuberías (pipelines) principales: una para capturar las características semánticas de nivel superior de la imagen a partir de los datos de fMRI, y otra para capturar los detalles de nivel inferior de la imagen. La primera tubería se entrena mediante aprendizaje contrastivo para hacer que la representación latente de la fMRI sea similar al embedding de CLIP de la imagen, permitiendo así que el modelo capture las características semánticas. La segunda tubería se entrena utilizando modelos de autoencoder de difusión para capturar los detalles de bajo nivel de la imagen. Posteriormente, ambas tuberías se combinan para reconstruir la imagen a partir de los datos de fMRI utilizando el modelo Versatile Diffusion.

> **Nota**
> Este proyecto aún se encuentra en desarrollo y no está listo para su despliegue, ¡pero siéntete libre de hacer un fork y usarlo para tus propios fines!

## Fuente de Datos

El conjunto de datos utilizado en este proyecto proviene del Natural Scenes Dataset (NSD), que es un dataset de fMRI a gran escala realizado con una intensidad de campo ultra alta (7T) en el Center of Magnetic Resonance Research (CMRR) de la Universidad de Minnesota. El dataset consiste en mediciones de fMRI de alta resolución de cerebro completo de 8 sujetos adultos sanos mientras veían miles de escenas naturales en color a lo largo de 30–40 sesiones de escaneo. Mientras veían estas imágenes, los sujetos participaban en una tarea de reconocimiento continuo en la que informaban si habían visto cada imagen dada en cualquier momento del experimento. [^1^]

## Stack Tecnológico

El proyecto utiliza las siguientes tecnologías y librerías:

- ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=PyTorch&logoColor=white)
- ![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=NumPy&logoColor=white)
- ![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FF4785?style=for-the-badge&logo=HuggingFace&logoColor=white)
- ![Diffusers](https://img.shields.io/badge/Diffusers-005571?style=for-the-badge&logo=Diffusers&logoColor=white)
- ![MLflow](https://img.shields.io/badge/MLflow-A10020?style=for-the-badge&logo=MLflow&logoColor=white)
- ![DVC](https://img.shields.io/badge/DVC-945DD6?style=for-the-badge&logo=Data%20Version%20Control&logoColor=white)


### Referencias

[^1^]: [Natural Scenes Dataset (NSD)](https://naturalscenesdataset.org/)


<!-- MARKDOWN LINKS & IMAGES -->
[contributors-shield]: https://img.shields.io/github/contributors/ahmed-alllam/BrainLens.svg?style=for-the-badge
[contributors-url]: https://github.com/ahmed-alllam/BrainLens/graphs/contributors
[forks-shield]: https://img.shields.io/github/forks/ahmed-alllam/BrainLens.svg?style=for-the-badge
[forks-url]: https://github.com/ahmed-alllam/BrainLens/network/members
[stars-shield]: https://img.shields.io/github/stars/ahmed-alllam/BrainLens.svg?style=for-the-badge
[stars-url]: https://github.com/ahmed-alllam/BrainLens/stargazers
[issues-shield]: https://img.shields.io/github/issues/ahmed-alllam/BrainLens.svg?style=for-the-badge
[issues-url]: https://github.com/ahmed-alllam/BrainLens/issues
[license-shield]: https://img.shields.io/github/license/ahmed-alllam/BrainLens.svg?style=for-the-badge
[license-url]: https://github.com/ahmed-alllam/BrainLens/blob/main/LICENSE
[linkedin-shield]: https://img.shields.io/badge/-LinkedIn-black.svg?style=for-the-badge&logo=linkedin&colorB=555
[linkedin-url]: https://linkedin.com/in/ahmed-e-allam
[product-screenshot]: images/screenshot.png
