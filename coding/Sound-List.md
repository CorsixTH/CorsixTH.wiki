### Introduction

The table below consists of all of the sounds extracted from the English retail version of Theme Hospital. The sounds are located in **SOUND-0.DAT** under the **\SOUND\DATA** directory. The other **SOUND-X.DAT** files contain the sound for other language of the game.

There are various tools that can be used to extract the sounds from the game. I used a tool called [DKSound (Dungeon Keeper Sound v1.0)](http://dungeon-keeper.net/index.php?option=com_remository&Itemid=79&func=startdown&id=108) which was designed for Dungeon Keeper but uses the same file format. When opening a file you can choose the option for Theme Hospital format files. The program is in French but it is pretty easy to figure out, the "Extract Selected" feature is a button on the toolbar and does not appear on the menus.

![dksound_open](https://f.cloud.github.com/assets/4965487/2302258/c6456da0-a173-11e3-8e4b-716d0253cbd1.png)

**Above:** When using the DKSound tool you can select the option to open Theme Hospital sound files.

![dksound_main](https://f.cloud.github.com/assets/4965487/2302259/c6460774-a173-11e3-86ea-e3074f0fae88.png)

**Above:** Once you have opened the DAT file you will see its contents.

### Extract sounds using CorsixTH

You can also use CorsixTH itself to extract the sound files from the game. This requires editing a line in the audio.lua file. 

For extracting sound files, you can open CorsixTH's audio.lua and uncomment the line  
` --self:dumpSoundArchive[ [ E:\CPP\2K8\CorsixTH\DataRaw\Sound\ ] ] `

Then it will look like this: 

` self:dumpSoundArchive[ [ E:\CPP\2K8\CorsixTH\DataRaw\Sound\ ] ] `

You can do this with a program like [Notepad++](http://notepad-plus-plus.org/download).

All of the .wav files will then be created in the named directory, which you can also edit if you want. Then it will be placed in the directory you've chosen. The path must end with ''\'' or it won't work.

The size of the extracted sounds will be 16,2 MB.

### Sounds


  Filename | Size (bytes) | Description
  ---------|--------------|------------
  ADDITEMJ.WAV | 6384 | Add item menu
  ALIEN001.WAV | 48160 | Announcer: "Red alert, alien attack!"
  ALIEN002.WAV | 47072 | Announcer: "Aliens have landed, help!"
  ALIEN003.WAV | 82080 | Announcer: "Aliens do exist and are in the building!"
  ALIEN004.WAV | 75072 | Announcer: "Aliens are requested not to disrupt the hospital too much!"
  ALIEN005.WAV | 54496 | Announcer: "Aliens, please sign the visitors book"
  ALIENSHP.WAV | 50752 | Alien spaceship noise
  ANGEL.WAV | 31136 | Angel SFX
  APPEAR.WAV | 78656 | Appear SFX (Harp)
  ATMOS.WAV | 117920 | Quiet atmospheric noise
  AUCTION.WAV | 15024 | Auction hammer hits wood
  AUT_KLNK.WAV | 16912 | Auto-autopsy machine klink (Metal)
  AUT_OPEN.WAV | 48800 | Auto-autopsy machine door open (Motor)
  AUT_OUT.WAV | 81232 | Auto-autopsy machine out (Motor Spin-up)
  AUT_ROCK.WAV | 11024 | Auto-autopsy machine rock
  BALLCUS2.WAV | 10208 | Pool ball hits cushion (Quiet)
  BALLCUSH.WAV | 11312 | Pool ball hits cushion
  BALLHIT.WAV | 11936 | Pool balls hitting each other
  BALLHIT2.WAV | 12944 | Pool balls hitting each other
  BELL.WAV | 52512 | Bell for when a new icon appears, to be clicked on
  BM_CHAIR.WAV | 72272 | Blood machine chair
  BM_LEVER.WAV | 5632 | Blood machine lever
  BM_OPEN2.WAV | 25104 | Blood machine open
  BM_PUMP.WAV | 17456 | Blood machine pump
  BM_SQSH.WAV | 18080 | Blood machine squish
  BM_TV.WAV | 31200 | Blood Machine
  BOMB.WAV | 19792 | Place litter bomb?
  BONESUP.WAV | 38352 | Something spinning up
  BONUS2.WAV | 29408 | Cash register SFX
  BONUSAL2.WAV | 46112 | Triple cash register SFX
  BOO.WAV | 63472 | Boo! (patient death)
  BOOKBACK.WAV | 10928 | Placing book back on shelf?
  BOOKPAGE.WAV | 21328 | Turning page in a book
  BRE_IN.WAV | 9104 | Breathe in
  BRE_OUT.WAV | 10896 | Breathe out
  BUCKET.WAV | 21312 | Metal bucket being placed on floor (cast remover machine)
  BUCKUP.WAV | 28192 | Metal bucket being picked up (cast remover machine)
  BUILDCLK.WAV | 6864 | Building click (place window/door)
  CAMCLICK.WAV | 4576 | Camera click (sound you hear when taking a screenshot)
  CANDROP.WAV | 36208 | Soda can dropping (drinks machine)
  CARDIO1.WAV | 15088 | Cardiogram machine footstep 1
  CARDIO2.WAV | 11776 | Cardiogram machine footstep 2
  CASHREG.WAV | 36032 | Cash register SFX
  CCABSHRT.WAV | 14496 | ?
  CHALKCUE.WAV | 5712 | Chalking a pool cue
  CHEAT001.WAV | 59424 | Announcer: "Hospital administrator is cheating!"
  CHEAT002.WAV | 54752 | Announcer: "Warning! A cheat is running the hospital"
  CHEAT003.WAV | 44448 | Announcer: "Cheat alert! Cheat alert!"
  CHEER.WAV | 79568 | Cheer! (patient cured)
  CHOPPER2.WAV | 58576 | Helicopter
  CLOTHES.WAV | 9584 | Clothes
  CNTDOWN.WAV | 10176 | Countdown tick
  COINSLT2.WAV | 32656 | Coin dropped into slot (drinks machine)
  DE_BUILD.WAV | 6240 | ?
  DEADRAT2.WAV | 14192 | Dead rat
  DECONTAM.WAV | 140256 | Decontamination machine
  DELANAME.WAV | 6656 | Delete character (name entry)
  DELITEMJ.WAV | 1776 | Delete item menu
  DEVACCIN.WAV | 7616 | Inflator machine
  DICE122M.WAV | 171072 | Game board screen
  DICEYFIN.WAV | 158304 | Final dicey game board screen
  DNA.WAV | 13232 | DNA machine
  DOORCLO2.WAV | 15072 | Door close
  DOOROPE3.WAV | 25664 | Door open
  ELEDOOR2.WAV | 47376 | Electric door open (hospital doors)
  EMERG001.WAV | 85280 | Announcer: "Staff announcement, incoming patients with heaped piles"
  EMERG002.WAV | 75728 | Announcer: "Staff announcement, patients with the squits are on the way"
  EMERG003.WAV | 95264 | Announcer: "Staff announcement, incoming patients with television personalities"
  EMERG004.WAV | 81568 | Announcer: "Staff announcement, patients with uncommon cold on the way"
  EMERG005.WAV | 85248 | Announcer: "Staff announcement, incoming patients with fractured bones"
  EMERG006.WAV | 82240 | Announcer: "Staff announcement, patients with invisibility arriving"
  EMERG007.WAV | 75424 | Announcer: "Staff announcement, incoming patients with bloaty head"
  EMERG008.WAV | 78448 | Announcer: "Staff announcement, patients with hairyitis on the way"
  EMERG009.WAV | 80800 | Announcer: "Staff announcement, incoming patients with the king syndrome"
  EMERG010.WAV | 88224 | Announcer: "Staff announcement, patients arriving with serious radiations"
  EMERG011.WAV | 78496 | Announcer: "Staff announcement, incoming patients with slack tongue"
  EMERG012.WAV | 80032 | Announcer: "Staff announcement, incoming patients with baldness"
  EMERG013.WAV | 83360 | Announcer: "Staff announcement, patients with discrete itching arriving"
  EMERG014.WAV | 77216 | Announcer: "Staff announcement, incoming patients with jellitis"
  EMERG015.WAV | 86048 | Announcer: "Staff announcement, incoming patients with sleeping illness"
  EMERG016.WAV | 74080 | Announcer: "Staff announcement, patients with broken wind arriving"
  EMERG017.WAV | 75680 | Announcer: "Staff announcement, incoming patients with sweaty palms"
  EMERG018.WAV | 86832 | Announcer: "Staff announcement, incoming patients with unexpected swelling"
  EMERG019.WAV | 76064 | Announcer: "Staff announcement, patients with gut rot arriving"
  EMERG020.WAV | 86592 | Announcer: "Staff announcement, incoming patients with alien DNA"
  EMERG021.WAV | 73936 | Announcer: "Staff announcement, patients arriving with pregnancy"
  EMERG022.WAV | 89760 | Announcer: "Staff announcement, incoming patients with transparancy"
  EMERG023.WAV | 85920 | Announcer: "Staff announcement, patients with spare ribs incoming"
  EMERG024.WAV | 89360 | Announcer: "Staff announcement, incoming patients with kidney beans"
  EMERG025.WAV | 87072 | Announcer: "Staff announcement, patients with broken hearts arriving"
  EMERG026.WAV | 101536 | Announcer: "Staff announcement, incoming patients with ruptured nodules"
  EMERG027.WAV | 83232 | Announcer: "Staff announcement, incoming patients with infectious laughter"
  EMERG028.WAV | 86432 | Announcer: "Staff announcement, patients with corrugated ankles on the way"
  EMERG029.WAV | 91680 | Announcer: "Staff announcement, incoming patients with chronic nose hair"
  EMERG030.WAV | 93856 | Announcer: "Staff announcement, incoming patients with 3rd degree sideburns"
  EMERG031.WAV | 87200 | Announcer: "Staff announcement, patients with fake blood incoming"
  EMERG032.WAV | 94624 | Announcer: "Staff announcement, incoming patients with gastric ejections"
  EMERG033.WAV | 80288 | Announcer: "Staff announcement, patients arriving with iron lungs"
  EMERG034.WAV | 84640 | Announcer: "Staff announcement, incoming patients with golf stones.
  ENTANAME.WAV | 7328 | Enter character (name entry)
  EPID001.WAV | 47392 | Announcer: "Epidemic alert, standby!"
  EPID002.WAV | 67104 | Announcer: "Staff announcement, epidemic warning!"
  EPID003.WAV | 51168 | Announcer: "Warning, epidemic alert!"
  EPID004.WAV | 19168 | Announcer: "Warning!"
  EPID005.WAV | 53920 | Announcer: "Epidemic over, stand down"
  EPID006.WAV | 37280 | Announcer: "Epidemic now under control"
  EPID007.WAV | 34848 | Announcer: "Epidemic contained"
  EPID008.WAV | 43616 | Announcer: "Epidemic emergency over"
  EXPLODE.WAV | 72736 | Explosion
  FALLOVER.WAV | 23472 | Fall over
  FANFARE.WAV | 92160 | Fanfare (hospital opening)
  FARTFIVE.WAV | 90528 | Fart five
  FARTFOUR.WAV | 39840 | Fart four
  FARTONE.WAV | 23808 | Fart one
  FARTTHRE.WAV | 42272 | Fart three
  FARTTWO.WAV | 25120 | Fart two
  FAX_0.WAV | 5296 | Fax machine digit 0
  FAX_1.WAV | 6672 | Fax machine digit 1
  FAX_2.WAV | 6672 | Fax machine digit 2
  FAX_3.WAV | 6832 | Fax machine digit 3
  FAX_4.WAV | 5392 | Fax machine digit 4
  FAX_5.WAV | 5360 | Fax machine digit 5
  FAX_6.WAV | 5328 | Fax machine digit 6
  FAX_7.WAV | 5392 | Fax machine digit 7
  FAX_8.WAV | 5392 | Fax machine digit 8
  FAX_9.WAV | 5264 | Fax machine digit 9
  FAX_IN.WAV | 55584 | Fax machine incoming
  FAX_NO.WAV | 138320 | Fax machine reject
  FAX_YES.WAV | 126752 | Fax machine accept
  FLAP_1.WAV | 26640 | Double door flapping 1
  FLAP_2.WAV | 24544 | Double door flapping 2
  FLAP_3.WAV | 15696 | Double door flapping 3
  FOOTTAP.WAV | 4416 | Foot tap
  FRAC_MTR.WAV | 22512 | Fracture clinic machine motor
  FRACSLAM.WAV | 16464 | Fracture clinic machine slam
  FRACTAP2.WAV | 44240 | Fracture clinic machine removing cast
  FUSE.WAV | 11296 | Litter bomb fuse
  GETHEAD.WAV | 13888 | Inflator machine
  GETUP.WAV | 7344 | Get up
  GLASSTAP.WAV | 1456 | Glass tap
  HAIRMTR.WAV | 30000 | Hair restorer machine motor
  HAMMER.WAV | 16032 | Hammer (Handyman)
  HEADFILL.WAV | 39440 | Inflate head (inflator machine)
  HLIGHT5.WAV | 35216 | Cursor highlight
  HLIGHTP2.WAV | 35232 | Mouse over highlight
  IGNITE2.WAV | 36832 | Mouse over highlight
  INUSE006.WAV | 72512 | Blow torch ignite (handyman)
  ISPOT001.WAV | 82992 | In use SFX (auto-autopsy or hair restorer)
  ISPOT002.WAV | 63696 | Phone ringing (inside spot effect)
  ISPOT003.WAV | 34320 | Coughing (inside spot effect)
  ISPOT004.WAV | 89808 | Coughing (inside spot effect)
  ISPOT005.WAV | 76096 | Coughing (inside spot effect)
  ISPOT006.WAV | 55136 | Coughing (inside spot effect)
  ISPOT007.WAV | 72656 | Coughing (inside spot effect)
  ISPOT008.WAV | 71104 | Coughing (inside spot effect)
  ISPOT009.WAV | 68016 | Coughing (inside spot effect)
  ISPOT010.WAV | 39328 | Burping (inside spot effect)
  ISPOT011.WAV | 36560 | Sneezing (inside spot effect)
  ISPOT012.WAV | 32848 | Sneezing (inside spot effect)
  ISPOT013.WAV | 62272 | Coughing (inside spot effect)
  ISPOT014.WAV | 88672 | Phone ringing (inside spot effect)
  ISPOT015.WAV | 91664 | Phone ringing (inside spot effect)
  ISPOT016.WAV | 31856 | Farting (inside spot effect)
  ISPOT017.WAV | 86544 | Phone ringing (inside spot effect)
  ISPOT018.WAV | 89008 | Phone ringing (inside spot effect)
  ISPOT019.WAV | 34640 | Sneezing (inside spot effect)
  ISPOT020.WAV | 28368 | Burping (inside spot effect)
  ISPOT021.WAV | 22416 | Burping (inside spot effect)
  ISPOT022.WAV | 33360 | Burping (inside spot effect)
  ISPOT023.WAV | 59136 | Burping (inside spot effect)
  ISPOT024.WAV | 157392 | Coughing (inside spot effect)
  ISPOT025.WAV | 58960 | Coughing (inside spot effect)
  ISPOT026.WAV | 33520 | Farting (inside spot effect)
  ISPOT027.WAV | 31856 | Farting (inside spot effect)
  JELFLOOR.WAV | 47200 | Jelly vat machine floor
  JELLBUZZ.WAV | 18496 | Jelly vat machine buzz
  JELLCLOS.WAV | 16304 | Jelly vat machine close
  JELLOPEN.WAV | 32400 | Jelly vat machine open
  JELLPOUR.WAV | 49040 | Jelly vat machine pour
  KNOCK.WAV | 5472 | Knocking a door (patient)
  LAVA001.WAV | 7328 | Lava pool bubble (grim reaper)
  LAVA002.WAV | 11200 | Lava pool bubble (grim reaper)
  LAVA003.WAV | 6832 | Lava pool bubble (grim reaper)
  LAVA004.WAV | 9856 | Lava pool bubble (grim reaper)
  LAVA005.WAV | 3632 | Lava pool bubble (grim reaper)
  LAVAFALL.WAV | 16608 | Patient fall into lava pool (grim reaper)
  MACHWARN.WAV | 120016 | Machine failure warning alarm
  MAINT004.WAV | 62368 | Announcer: "Handyman call to repair tongue slicer"
  MAINT005.WAV | 61680 | Announcer: "Handyman to repair x-ray please"
  MAINT006.WAV | 63520 | Announcer: "Handyman call to repair DNA fixer"
  MAINT007.WAV | 53984 | Announcer: "Maintenance required in hair restorer"
  MAINT008.WAV | 78752 | Announcer: "Handyman, please repair electrolysis machine"
  MAINT009.WAV | 55136 | Announcer: "Maintenance required in jelly vat"
  MAINT010.WAV | 60832 | Announcer: "Handyman call to cardio machine"
  MAINT011.WAV | 72560 | Announcer: "Handyman, please repair diagnosis machine"
  MAINT012.WAV | 68128 | Announcer: "Maintenance required in decontamination"
  MAINT013.WAV | 69280 | Announcer: "Handyman, please maintain inflator"
  MAINT014.WAV | 60512 | Announcer: "Maintenance required in fracture machine"
  MAINT015.WAV | 46944 | Announcer: "Handyman call to blood machine"
  MAINT016.WAV | 56928 | Announcer: "Handyman to attend ultrascanner"
  MORPH.WAV | 80976 | People morphing back to themselves
  NEWFAX.WAV | 10896 | New fax alert
  NEWSFOLD.WAV | 21248 | Newspaper folding
  NEWSTURN.WAV | 36944 | Newspaper turning page
  NO4.WAV | 5744 | Menu item click
  NULL.WAV | 128 | Null sound
  OCABSHRT.WAV | 16144 | Filing cabinet
  OPARM.WAV | 26272 | Light above operating table
  OPENFLAP.WAV | 16208 | Open training chair?
  PAGETUR2.WAV | 8032 | Page turn
  PHCABCL.WAV | 10992 | Pharmacy cabinet
  PHCABO.WAV | 19312 | Pharmacy cabinet
  PHTAP.WAV | 6160 | Pharmacy cabinet
  PICKUP.WAV | 7040 | Pickup
  PICKUPSM.WAV | 5952 | Pickup small
  PLAC_ST2.WAV | 10064 | Place staff
  PLACE_R.WAV | 6960 | Placing an object down
  POOLSHT2.WAV | 9696 | Pool table shot
  POOPLOP3.WAV | 88816 | Poo plop
  POOTHUD.WAV | 19536 | Poo thud
  POP.WAV | 23888 | Head pop (inflator machine)
  POUR.WAV | 41904 | Pour liquid (pharmacy cabinet)
  PROJDOWN.WAV | 36944 | Projector screen down
  PROJON.WAV | 3008 | Projector switch on
  PROJPILE.WAV | 5312 | Projector
  PROJSLID.WAV | 10816 | Projector slide
  PROJTAP.WAV | 5216 | Projector tap
  PROJUP.WAV | 36640 | Projector screen up
  PUKE.WAV | 41232 | Puke
  PUKE2.WAV | 55584 | Puke
  QUAKE001.WAV | 52896 | Announcer: "Warning! Earthquake reported"
  QUAKE002.WAV | 46816 | Announcer: "Warning! Earthquake Imminent"
  QUAKE003.WAV | 43488 | Announcer: "Attention! Earthquake warning"
  QUAKE004.WAV | 47520 | Announcer: "Attention! Earthquake on the way"
  QUAKE2.WAV | 52736 | Earthquake rumble
  RAND001.WAV | 46048 | Announcer: "White courtesy phone"
  RAND002.WAV | 54304 | Announcer: "Doctor Jacob to psychiatry please"
  RAND003.WAV | 48864 | Announcer: "No smoking in the hospital please"
  RAND005.WAV | 64928 | Announcer: "Patients are reminded not to die in the corridors"
  RAND006.WAV | 63184 | Announcer: "Coughs and sneezes spread diseases"
  RAND008.WAV | 56160 | Announcer: "Patient message: chequebooks required"
  RAND009.WAV | 59680 | Announcer: "Patient message: credit cards required"
  RAND010.WAV | 60192 | Announcer: "Quiet please, people are sick"
  RAND012.WAV | 59744 | Announcer: "Patients are asked not to vomit too much"
  RAND013.WAV | 52960 | Announcer: "Warning! This is a warning"
  RAND016.WAV | 51616 | Announcer: "Patients are here at their own risk"
  RAND017.WAV | 65312 | Announcer: "Mad patients are asked to be as quiet as possible"
  RAND018.WAV | 55008 | Announcer: "Patients are asked to be patient"
  RAND019.WAV | 56672 | Announcer: "Patients are asked to wait quietly"
  RAND021.WAV | 48736 | Announcer: "Please do not litter the hospital"
  RAND022.WAV | 51680 | Announcer: "Dropping litter is against the rules"
  RAND024.WAV | 67872 | Announcer: "Patients please keep your germs to yourself"
  RAND025.WAV | 53664 | Announcer: "Patients must have their chequebooks ready"
  RAND026.WAV | 59808 | Announcer: "Patients, have your credit cards ready"
  RAND027.WAV | 58528 | Announcer: "Terminal patients to the front of the queue"
  RAND028.WAV | 55456 | Announcer: "Please form orderly queues"
  RAND029.WAV | 62304 | Announcer: "Lookout for other Bullfrog products"
  RAND030.WAV | 33888 | Announcer: "No loitering"
  RAND031.WAV | 23328 | Announcer: "No littering"
  RAND032.WAV | 29024 | Announcer: "NO vomiting"
  RAND033.WAV | 67872 | Announcer: "Staff members are reminded to rest frequently"
  RAND034.WAV | 80928 | Announcer: "Today's special offer: half price hair replacement"
  RAND035.WAV | 75040 | Announcer: "Mrs Burkenhair to the rear exit please"
  RAND036.WAV | 64800 | Announcer: "Please don't feed the vermin, thank you!"
  RAND037.WAV | 85280 | Announcer: "Patients are kindly reminded to groan quietly, thank you!"
  RAND040.WAV | 29088 | Announcer: "Litterbomb warning"
  RAND041.WAV | 70048 | Announcer: "I'm fed up with annoncing, I want to go home"
  RAND044.WAV | 79264 | Announcer: "Could people please try not to be sick in the corridors"
  RAND045.WAV | 92704 | Announcer: "Doctor Lector report to security please, Doctor Lector to security"
  RAND046.WAV | 49696 | Announcer: "Your soundcard is working"
  REAPCOME.WAV | 43008 | Grim reaper appear
  REAPERGO.WAV | 39104 | Grim reaper disappear
  REAPSWIP.WAV | 25904 | Grim reaper swipe
  REQD001.WAV | 66848 | Announcer: "Doctor, attend immediatly in cardio please"
  REQD002.WAV | 61728 | Announcer: "Doctor, attend attend in the scanner room please"
  REQD003.WAV | 68768 | Announcer: "Doctor, attend attend in psychaitry please"
  REQD004.WAV | 53024 | Announcer: "Nurse required in fracture clinic please"
  REQD005.WAV | 53280 | Announcer: "Doctor needed in slack tongue clinic"
  REQD006.WAV | 53600 | Announcer: "Doctor required in blood machine room"
  REQD007.WAV | 48288 | Announcer: "Doctor wanted in ultrascan"
  REQD008.WAV | 52320 | Announcer: "Doctor required in GP's office"
  REQD009.WAV | 37408 | Announcer: "Nurse required in ward"
  REQD010.WAV | 63008 | Announcer: "Two surgeons required in operating theater"
  REQD011.WAV | 64480 | Announcer: "Another surgeon required in operating theater"
  REQD012.WAV | 51104 | Announcer: "Nurse required on pharmacy"
  REQD013.WAV | 48032 | Announcer: "Doctor required in x-ray"
  REQD014.WAV | 54176 | Announcer: "Doctor required in inflator room"
  REQD015.WAV | 53344 | Announcer: "Doctor required in DNA fixer"
  REQD016.WAV | 48576 | Announcer: "Doctor needed in hair restoration"
  REQD017.WAV | 46736 | Announcer: "Doctor required in training"
  REQD019.WAV | 52960 | Announcer: "Doctor wanted in electrolysis"
  REQD020.WAV | 39392 | Announcer: "Doctor required in jelly vat"
  REQD021.WAV | 62752 | Announcer: "Doctor required on general diagnosis"
  REQD023.WAV | 64672 | Announcer: "Reasercher needed in research department"
  REQD024.WAV | 66336 | Announcer: "Doctor required in decontamination"
  RESEARCH.WAV | 200736 | Research screen background loop
  ROCKET.WAV | 32464 | Rocket launch
  SACK.WAV | 15488 | Sack staff
  SACK001.WAV | 31008 | Announcer: "Doctor dismissed"
  SACK002.WAV | 39200 | Announcer: "Doctor is leaving"
  SACK003.WAV | 34912 | Announcer: "Doctor on the way out"
  SACK004.WAV | 33824 | Announcer: "Nurse is leaving"
  SACK005.WAV | 34080 | Announcer: "Nurse is leaving now"
  SACK006.WAV | 54880 | Announcer: "Sacked handyman on the way out"
  SACK007.WAV | 56992 | Announcer: "Receptionist has been asked to leave"
  SACK008.WAV | 42656 | Announcer: "Receptionist is leaving"
  SACK009.WAV | 51056 | Announcer: "Staff member has been poached"
  SACK010.WAV | 45360 | Announcer: "Doctor has been poached"
  SCANDOWN.WAV | 9904 | Scanner machine down
  SCANHUM.WAV | 20816 | Scanner machine hum
  SCANLVR.WAV | 17392 | Scanner machine lever
  SCANMTR.WAV | 37296 | Scanner machine motor
  SCANMTR2.WAV | 77024 | Scanner machine motor
  SCLICK.WAV | 9424 | Click
  SCNBEEP1.WAV | 6976 | Scanner machine beep
  SCNBEEP2.WAV | 7136 | Scanner machine beep
  SCNBEEP3.WAV | 7056 | Scanner machine beep
  SCRATCH.WAV | 5776 | Scratch
  SELECTX.WAV | 2032 | Close window button click
  SHAKHNDS.WAV | 4096 | Shake hands
  SHOTGUN.WAV | 42448 | Shotgun (rat shoot)
  SHUTFLAP.WAV | 10768 | ?
  SIT.WAV | 6080 | Sit
  SLICESQ1.WAV | 13776 | Slicer machine
  SLICESQ2.WAV | 21376 | Slicer machine
  SM_OBJ.WAV | 8064 | Small object
  SMFLAP.WAV | 12016 | Door flap
  SNAPSHOT.WAV | 25184 | Camera snapshot
  SORRY001.WAV | 43808 | Announcer: "We apologise for the amount of litter"
  SORRY002.WAV | 48928 | Announcer: "We apologise for the extreme cold"
  SORRY003.WAV | 48800 | Announcer: "We're sorry for the excessive heat"
  SORRY004.WAV | 68832 | Announcer: "Apologies to patients, the radiators are malfunctioning"
  SORRY005.WAV | 54624 | Announcer: "Vomit warning, mind your feet"
  SORRY006.WAV | 69792 | Announcer: "Maintinence, puke alert in the corridor"
  SPARK.WAV | 18864 | Electric spark (electrolysis machine)
  SQUEAK1.WAV | 5600 | Mechanical squeak
  SSPARK.WAV | 13824 | Electric spark (electrolysis machine)
  SWALLOW.WAV | 18528 | Patient swallow
  SWEEP.WAV | 8192 | Sweeping
  SWOOSH.WAV | 5696 | Swoosh (object rotation)
  TAPTURN.WAV | 7136 | Tap turning (faucet)
  TFLUSH.WAV | 89104 | Toilet flush (wc)
  THERM_IN.WAV | 11936 | Insert tube (inflator machine)
  TICKTOCK.WAV | 35328 | Clock tick tock (timer)
  TOILETC.WAV | 18912 | Toilet cubicle close (wc stall)
  TOILETO.WAV | 16416 | Toiler cubicle open (wc stall)
  TONGCHOP.WAV | 17184 | Tongue chop (slicer machine)
  TONGUE1.WAV | 32800 | Tongue stretch (slicer machine)
  TORCH2.WAV | 20192 | Blow torch flame (handyman)
  TROLLEY.WAV | 36624 | Trolley
  TYPING.WAV | 6064 | Keyboard typing
  ULTRAHUM.WAV | 7840 | Scanner hum
  UPDOWN.WAV | 43536 | Up down?
  UZIBRST.WAV | 40112 | Uzi burst (rat shoot)
  VACCIN.WAV | 7616 | Vaccum insert (inflator machine)
  VGM001.WAV | 20736 | Vidoe game SFX
  VGM002.WAV | 48768 | Vidoe game SFX
  VGM003.WAV | 26368 | Vidoe game SFX
  VGM004.WAV | 17168 | Vidoe game SFX
  VGM005.WAV | 36400 | Vidoe game SFX
  VGMEND.WAV | 49984 | Video game end SFX
  VIP001.WAV | 69280 | Announcer: "Watch out, we've got a VIP in the building"
  VIP002.WAV | 59488 | Announcer: "A VIP has entered the building"
  VIP003.WAV | 56608 | Announcer: "A VIP is currently visiting"
  VIP004.WAV | 56160 | Announcer: "A VIP is touring the building"
  VIP005.WAV | 45344 | Announcer: "We have a VIP with us"
  VIP008.WAV | 55248 | Announcer: "A man from the ministry is in the hospital"
  VOMSPLAT.WAV | 21424 | Vomit splat
  WATER.WAV | 53584 | Running water
  WATER4.WAV | 30544 | Running water
  WEE.WAV | 80608 | Peeing
  WETTING3.WAV | 41024 | Running water
  WRONG2.WAV | 4000 | Wrong (invalid object placement)
  XRAY2.WAV | 6576 | X-ray flash
  YAWN1.WAV | 74192 | Yawning
  YESX.WAV | 7152 | Yes click


The table above consists of my best effort to identify the sounds where possible. Feel free to correct any errors or add additional information where necessary. If you do not have the required wiki access to do this then leave a comment below or contact me and I'll make the necessary changes for you.