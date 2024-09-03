<p align="center">(Recommended procedure with Microsoft Windows)</p>

Prerequisites: Before starting, you must have correctly installed the driver (available here: https://www.wemos.cc/en/latest/ch340_driver.html) and connected your Wemos D1 mini card.

The firmware (part of the software managing the hardware) and the application (part managing the web interface) of the WeThermic weather station are available (already compiled and ready to use) here: https://github.com/fra589/WeThermic/releases

1) Download the latest available release of both elements:
  - WeThermic.firmware\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
  - WeThermic.application\_v<span>_X.Y.ZZZZZZZZ_</span>.bin 
2) Download the "Flash download tool" software here: https://www.espressif.com/en/support/download/other-tools
  - Unzip and run the unzipped program: flash_download_tool_<version>.exe
<p align="center"><img align="center" width="80%" src="https://github.com/user-attachments/assets/df4e3046-ee23-4163-bdef-d7daa41f1958" /></p>

  - Click OK.
<p align="center"><img align="center" src="https://github.com/user-attachments/assets/e74b6183-09a2-471a-9ed5-2db7c9eda94f" /></p>

   - Cochez la première ligne, puis cliquez sur le bouton ![image](https://github.com/fra589/BeCG/assets/19529154/0a2070db-9ae5-4d9f-b6db-38b3b736e7d8) de la même ligne pour sélectionner le fichier firmware et entres l'adresse = 0x0 dans la case à droite de la ligne,
   - cochez la deuxième ligne et sélectionnez le fichier application et entrez l'adresse 0x200000,
   - en bas de la fenêtre, sélectionnez le port COM sur lequel la carte Wemos D1 mini est conneté ainsi que la vitesse de communication (BAUD) à 921600,
   - enfin, cliquez sur le bouton START : 
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/a66bd473-149f-487a-8ef5-641c438d74a9" /></p>

   - A la fin du téléchargement dans la carte Wemos D1 mini, le programme de flashage affiche "FINISH" en bleu : 
<p align="center"><img align="center" src="https://github.com/fra589/BeCG/assets/19529154/16d94fb8-982c-4119-acbf-ea7dbca35241" /></p>

<h2 align="center" style="bold">
Votre carte Wemos D1 mini est prête<br />à faire fonctionner votre balance BeCG.
</h2>




