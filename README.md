# Hatem Zayeni 🇹🇳🇫🇷

**Docteur en mathématiques appliquées · Postdoctorant à l'Institut Pprime (Université de Poitiers)**

[Site web](https://hatem1264.github.io/website/) · [Google Scholar](https://scholar.google.com/citations?user=fLQWpKAAAAAJ) · [ORCID](https://orcid.org/0000-0002-5217-9618) · [ResearchGate](https://www.researchgate.net/profile/Hatem-Zayeni) · [LinkedIn](https://www.linkedin.com/in/zayeni-hatem-51ab61101/) · [Courriel](mailto:hatem.zayeni@univ-poitiers.fr)

Je développe des méthodes numériques pour les **problèmes inverses** et l'**assimilation de données** : reconstruire ce qu'on ne peut pas mesurer directement à partir de données partielles et bruitées, en mécanique des fluides comme en biomécanique.

Je travaille actuellement sur le projet **ANR InvABio**, qui étudie comment les cellules de glioblastome, une tumeur cérébrale, envahissent leur environnement. J'y développe des méthodes inverses pour identifier les forces et les déplacements à l'interface entre la cellule et la matrice extracellulaire.

<details>
<summary>🇬🇧 <b>In English</b></summary>
<br>

I am a postdoctoral researcher in applied mathematics at Institut Pprime (University of Poitiers, France). I develop numerical methods for **inverse problems** and **data assimilation**: reconstructing what cannot be measured directly from partial, noisy data, in fluid mechanics and biomechanics.

I currently work on the **ANR InvABio** project, which studies how glioblastoma cells invade their environment. See the [English version of my website](https://hatem1264.github.io/website/en/) for my research, publications and teaching.

</details>

## 🔬 Recherche

- **Problèmes inverses** : complétion de données de Cauchy, identification de sources et de paramètres
- **Régularisation** : méthode de régularisation évanescente (FRM), étendue aux équations de Stokes pendant ma thèse
- **Modélisation** : équations de Stokes stationnaires et non stationnaires, élasticité linéaire, imagerie biomédicale
- **Calcul scientifique** : éléments finis (FEM), solutions fondamentales (MFS), Galerkin discontinu, optimisation (Levenberg-Marquardt)

![Courbes de la solution reconstruite sur le bord d'un domaine : au fil des itérations, la reconstruction rejoint la solution exacte sur la partie inaccessible du bord](assets/regularisation-evanescente.jpg)

*Régularisation évanescente : à partir de mesures bruitées sur la partie accessible du bord, les itérations retrouvent la solution sur la partie inaccessible.*

## 📚 Publications

1. **An alternating source-informed reciprocity gap fading-regularization MFS algorithm for inverse point-source identification in the Stokes Cauchy problem**<br>
   H. Zayeni, A. Ben Abda, F. Delvare. *Engineering Analysis with Boundary Elements*, 2026. [Lire l'article](https://doi.org/10.1016/j.enganabound.2026.107176)
2. **Qualitative imaging of orthotropic elastic plates by first-iteration adjoint sensitivity maps: a reflection–transmission residual-wave interaction indicator**<br>
   H. Hafidi Alaoui, H. Zayeni. *Wave Motion*, 2026. [Lire l'article](https://doi.org/10.1016/j.wavemoti.2026.103863)
3. **Mixed hp-version discontinuous Galerkin method for the second order curl-curl operator**<br>
   S. Sayari, H. Zayeni. *Palestine Journal of Mathematics*, 2026. [Lire l'article](https://pjm.ppu.edu/paper/2673-mixed-hp-version-discontinuous-galerkin-method-second-order-curl-curl-operator)
4. **Fading regularization method for the stationary Stokes data assimilation problem**<br>
   H. Zayeni, A. Ben Abda, F. Delvare. *Computer Methods in Applied Mechanics and Engineering*, 2025. [Lire l'article](https://doi.org/10.1016/j.cma.2024.117450)
5. **Fading regularization MFS algorithm for the Cauchy problem associated with the two-dimensional Stokes equations**<br>
   H. Zayeni, A. Ben Abda, F. Delvare, F. Khayat. *Numerical Algorithms*, 2023. [Lire l'article](https://doi.org/10.1007/s11075-023-01543-8)
6. **Levenberg-Marquardt method for identifying Young's modulus of the elasticity imaging inverse problem**<br>
   T. Abdelhamid, F. Khayat, H. Zayeni, R. Chen. *Electronic Research Archive*, 2022. [Lire l'article](https://doi.org/10.3934/era.2022079)

Actes de conférence, travaux en cours et thèse : [liste complète sur mon site](https://hatem1264.github.io/website/publications.html) · [thèse sur HAL](https://hal.science/tel-05561459v1)

## 🚀 Codes en développement

| Projet | Description | Avancement |
| :-- | :-- | :-- |
| **FRM-MFS** | Package Python pour résoudre des EDP (problèmes directs et inverses) par la méthode des solutions fondamentales | 90 % |
| **FRM-FEM** | Package Python pour résoudre des EDP (problèmes directs et inverses) par la méthode des éléments finis | 50 % |

## 🛠️ Outils

| | |
| :-- | :-- |
| **Langages** | Python, C/C++, MATLAB, R |
| **Calcul scientifique** | FreeFEM, FEniCS, GetFEM, Firedrake, hIPPYlib |
| **Maillage et visualisation** | Gmsh, meshio, ParaView, Gnuplot |
| **IA et science des données** | PyTorch, TensorFlow, Scikit-Learn, Keras |
| **Environnement** | Linux, Git, GitHub, LaTeX |
