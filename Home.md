# 3.1
1. 
* Character LCDs er með mörg litil grids sem eru notuð til að display-a orð eða lítil icons en Graphical LCDs er einn stór grid sem er notað til að display-a myndir.
* RS pinninn leyfir microcontrollerinum að segja LCD-inu hvort það vill display-a data-ið.
* ??
* 32
* svo að skjarinn fær nóg af upplýsingum til að display-a rétta pixla á skjæannum
2. 
import adafruit_character_lcd.character_lcd as characterlcd
lcd = characterlcd.Character_LCD_RGB(lcd_rs, lcd_en, lcd_d4, lcd_d5, lcd_d6, lcd_d7, lcd_columns, lcd_rows, red, green, blue)
lcd.message = "Henrik\3 april"
* með 4 pinnum er microcontrollerinum lengur að senda upplýsingarnar en að nota 8 pinna.

# 3.2
1. 
* stepper motor er mótor sem er góður í nákvæmri staðsetningu og hraðastýringu á meðan DC mótor bara sníst.
* maður stjórnar servo motor með microcontroller.
* fer eftir því hvar rafmagnið kemur inn og út.
* magnar upp currentið
* Helsti munurinn á NPN og PNP er að NPN kveikir á þegar straumurinn streymir í gegnum grunninn. PNP smári kveikir á þegar enginn straumur er í botni hans.
3.
* til að stýra hraðanum á mótornum.
* resistorinn er til þess að takmarka currentið, diode leyfir rafmagni bara að renna í eina átt til að verja arduinoið sjálft frá motornum, svo að rafmagnið rennur ekki til baka. 

# 3.3
2.
* stjórna mótorum.
* L293D er með innbygðann diode.
* 8 gefur út 12V og 16 gefur út 5V
3.
* brushed DC motors eru notaðir í allt frá borvél að lestum og bílum.
* brushless DC motors eru notaðir t.d í tölvu viftur, motorarnir gera lítið af hljóði.
* stepper motors eru notaðir í klukkur því að þeir eru mjög nákvæm