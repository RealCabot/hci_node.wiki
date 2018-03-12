Festival is a text-to-speech module for Ubuntu. Festival is used by the sound_play node for speech synthesis. However, the default voice sounds bad. To change it:

1) Download and install [festvox-us-slt-hts_0.2010.10.25-2_all.deb](https://packages.debian.org/sid/all/festvox-us-slt-hts/download)
2) ``` echo "(set! voice_default 'voice_cmu_us_slt_arctic_hts)" | sudo tee -a /etc/festival.scm ```
4) To test if the new voice is working, enter into a terminal:
````
festival
(SayText "When I was a young boy")
