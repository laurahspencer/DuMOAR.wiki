_links and description of genomic data types_

### MBDBS-Seq 

#### Raw MBDBS-Seq data
- MBDBS-Seq data arrived from sequencing facilities in two folders, 4416/ and 4417/, each containing identical file names. These represent two separate runs of the same libraries.  4416/ contains reads 100bp long, and 4417/ contains reads 150bp long.  
- Raw MBDBS-Seq data from sequencing facility is located in the following places:
  - On Sedna: /share/nwfsc/knichols/Dungeness/MBDseq_UOdata/.  Checksums for these raw files are saved on Sedna here - /home/lspencer/DuMOAR/admin/checksums_no-concat_441[6,7].txt
  - On NOAA Google Drive: [crab epigenetics/raw-data-backup/MBD-BS/](https://drive.google.com/drive/folders/1WcaYzO0Agc5NwcmxxjeZ2ubFr-fFYw4i?usp=share_link), which include checksums generated from files on Sedna. 

#### Trimmed MBDBS-Seq data
- MBDBS-Seq data, trimmed using Trim Galore with the script [trim-mbdbs-before-concat.sh](https://raw.githubusercontent.com/laurahspencer/DuMOAR/main/scripts/trim-mbdbs-before-concat.sh), is located in the following places: 
  - On Sedna: /scratch/lspencer/DuMOAR/trimmed/before-concat  
  - Laura's NOAA Google Drive: [dungeness_2022/MBDSeq_trimmed](https://drive.google.com/drive/folders/1VkXEJbLpOXwmKK-PQyrmRr7ocke2zGiN?usp=share_link)

### RNA-Seq

#### Raw RNA-Seq data  
- On Sedna: /share/nwfsc/knichols/Dungeness/RNASeq_gill/  
- On NOAA Google Drive: [crab epigenetics/raw-data-backup/RNA-Seq/](https://drive.google.com/drive/folders/123e2zEDACSY7Go-2yn5KCuaz_1cICm6B?usp=share_link), which include checksums.  