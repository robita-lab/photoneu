<div align="center">


# [PHOTONEU](https://github.com/robita-lab/photoneu/)
## Light treatment for mice by computer vision and CNC Photobiomodulation

This project implement Convexity Defects Algorithm for segmenting overlapping mice from topview images.
The main algorithm uses 2 datasets:
- [Trimouse-161](https://zenodo.org/records/5851157)
<p align="center">
    <img src=".\photoneu\assets\trimouse-good.jpg" width="95%">
</p>

- [movAI](https://doi.org/10.5281/zenodo.24347098)
<p align="center">
    <img src=".\photoneu\assets\moveAI-final.jpg" width="95%">
</p>
    
[📚Documentation](https://github.com/robita-lab/photoneu/README.html) |
[🛠️ Installation](https://github.com/robita-lab/photoneu//docs/installation.html) |
[🌎 Home Page](https://www.udit.es/udit-investiga/grupo-de-investigacion-de-diseno-de-robotica-tecnologias-interactivas-e-inteligencia-artificial-robotics-design-interactive-technologies-and-artificial-intelligence-laboratory-robita-lab/) |
[🚨 News](https://github.com/robita-lab/photoneu/#news-and-in-the-news) |
[🪲 Reporting Issues](https://github.com/robita-lab/photoneu/issues)

[![License: LGPL v3](https://img.shields.io/badge/License-LGPL%20v3-blue.svg)](https://www.gnu.org/licenses/lgpl-3.0)

</div>

# Introduction

Photobiomodulation (PBM) treatment in small animals, such as mice, is the administration of light in a spedific body zone of the animal. This project researches on how to automate this process, that it is usually administered in a contact mode. 

This project  addresses the challenges by
introducing a novel remote PBM device capable of delivering precise doses overa smaller treatment area in an automated manner. The device employs computer vision techniques to detect mice within their home cage and administers PBM treatment in a controlled and reproducible fashion using a robotic arm
equipped with an infrared LED array at its end effector. 

# The PBM-Machine

This software implements the control system for a photobiomodulation machine. This is made by two main controllers: [Arduino-MEGA](./photoneu/Arduino) and [Raspberry-Pi](./photoneu/raspberryPi)

# [Code demo](photoneu/raspberryPi/dataAnalysis/convexity_defects_dataset.ipynb)

🐭 Following this Jupyter Notebook you can test the algorithm in both datasets.

# License

This project is primarily licensed under the GNU Lesser General Public License v3.0. Note that the software is provided "as is", without warranty of any kind, express or implied. If you use the code or data, please cite us! Note, artwork (DeepLabCut logo) and images are copyrighted; please do not take or use these images without written permission.
