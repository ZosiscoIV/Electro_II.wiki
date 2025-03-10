# Projet Electronique Digitale II - Documentation

**Dernière mise à jour** : 11/3

---

## 📋 Table des matières
1. [Objectifs du projet](#objectifs-du-projet)
2. [Répartition du travail](#répartition-du-travail)
3. [Schéma électronique](#schéma-électronique)
4. [État d'avancement](#état-davancement)
5. [Simulation](#simulation)
6. [Programmation](#programmation)
7. [Prochaines étapes](#prochaines-étapes)
8. [Documents annexes](#documents-annexes)

---

## 🎯 Objectifs du Projet
- **Objectif principal** : Mesurer les produits et indiquer le poids.  
- **Objectifs techniques** :  
  - [ ] Développer un systeme de pessee.  
  - [ ] Intégrer [composant Y].  
- **Objecctifs Personelles** :
  - *Antoine*
  - *Jiale* 
    - Mon objectif personnel est de créer site web pour le projet et essayer de récupérer les données calculer par le raspberry. Pour fusion, je souhaite 
      comprendre comment utiliser ce logiciel correctement et créer (peut-être) d'autre projet électronique, dans le futur, à l'aide de cette 
      application. A la fin de se projet, j'espère que je pourrai appendre des savoirs qui me serviront dans le futur (métiers(?)).
  - *Ann-Lore*  
  - *Theo*
  - *Thomas*
    - Mon objectif personnel est d’apprendre à concevoir et réaliser un circuit imprimé (PCB) de A à Z. Pour cela, je souhaite voir comment ce fait la conception schématique à l’aide de logiciels spécialisés comme Fusion. Cet apprentissage me permettrait de concrétiser des projets électroniques personnels, de prototyper des idées innovantes, et de gagner en autonomie dans la matérialisation de mes conceptions électroniques.



---

## 👥 Répartition du Travail
| Tâche                | Responsable   | Échéance   |  Statut      |
|----------------------|--------------|------------|---------------|
| Conception schéma    | Anne-Lore/Jiale    | 12/03      | ✅ Terminé    |
| Simulation           | Antoine      | 12/03      | ✅ Terminé    |
| Code firmware        | Théo/Thomas/Antoine  | 12/03      |  ✅ Terminé   |
| Rapport              | Thomas/Jiale | 12/03      | ✅ Terminé    |
| Site-Web             | Jiale        | 10/05      | ❌ En Cours   |


https://app.asana.com/0/1209622047589382/1209621968369577

---

## 🔌 Schéma Électronique
**Fichier Fusion 360** :  
- Composants clés :  
  - Microcontrôleur : Raspberry Pico.  
  - Capteurs : [Liste].  
  - Afficheur 7 segements

![Schéma électronique](lien_vers_image.png)  
*Schéma finalisé sous Fusion 360.*

---

## 📊 État d'Avancement
### **État d'Avancement de la Simulation**
On a vite finis la simulation qui a été delegué a Antoine. 
### **État d'Avancement de la Programation**
---

## ⚙️ Simulation
- **Outils** : 
  - wokwi. 
- **Liens vers simulations** : 
  - https://wokwi.com/projects/424594435232370689 

---


## 💻 Programmation
```
import machine
import time

class HX711:
    def __init__(self, dout, pd_sck, gain=128):
        print("Initializing HX711")
        self.PD_SCK = machine.Pin(pd_sck, machine.Pin.OUT)
        self.DOUT = machine.Pin(dout, machine.Pin.IN)
        
        self.GAIN = 0
        self.REFERENCE_UNIT = 1
        self.OFFSET = 0
        
        self.set_gain(gain)
        time.sleep_ms(1)
        print("HX711 Initialized")

    def convert_from_twos_complement(self, input_value):
        """Convert a 24-bit value in two's complement format to a signed integer."""
        if input_value & 0x800000:  # check if sign bit is set
            input_value -= 0x1000000  # convert to negative number
        return input_value

    def is_ready(self):
        """Check if the HX711 is ready to read data."""
        return self.DOUT.value() == 0

    def set_gain(self, gain):
        """Set the gain for the HX711."""
        print(f"Setting gain to {gain}")
        if gain == 128:
            self.GAIN = 1
        elif gain == 64:
            self.GAIN = 3
        elif gain == 32:
            self.GAIN = 2
        
        self.PD_SCK.off()
        self.read_raw_bytes()

    def read_next_bit(self):
        """Read the next bit from the HX711."""
        self.PD_SCK.on()
        self.PD_SCK.off()
        return int(self.DOUT.value())

    def read_next_byte(self):
        """Read a byte of data (8 bits) from the HX711."""
        byte_value = 0
        for _ in range(8):
            byte_value <<= 1
            byte_value |= self.read_next_bit()
        return byte_value 

    def read_raw_bytes(self):
        """Read 3 raw bytes from the HX711."""
        print("Reading raw bytes")
        print(f"DOUT value: {self.DOUT.value()}")
        while not self.is_ready():

            pass
        
        first_byte = self.read_next_byte()
        second_byte = self.read_next_byte()
        third_byte = self.read_next_byte()
        
        for _ in range(self.GAIN):
            self.read_next_bit()
        
        return [first_byte, second_byte, third_byte]

    def read_long(self):
        """Read a 24-bit signed integer from the HX711."""
        print("Reading long value")
        data_bytes = self.read_raw_bytes()
        
        # Combine the 3 bytes into one 24-bit value
        combined_value = (data_bytes[0] << 16) | (data_bytes[1] << 8) | data_bytes[2]
        
        # Convert from two's complement
        signed_value = self.convert_from_twos_complement(combined_value)
        
        # Calibration: Convert raw reading to kg
        weight_kg = (signed_value - self.OFFSET) / self.REFERENCE_UNIT
        
        return weight_kg

    def set_offset(self, offset):
        """Set the offset for calibration."""
        print(f"Setting offset to {offset}")
        self.OFFSET = offset

    def set_reference_unit(self, reference_unit):
        """Set the reference unit for calibration."""
        print(f"Setting reference unit to {reference_unit}")
        self.REFERENCE_UNIT = reference_unit


# 7-Segment Display Pins (common cathode)
SEGMENT_PINS = [27, 26, 22, 21, 20, 19, 18]
# Digit Select Pins
DIGIT_PINS = [2, 3]

# Segments for numbers 0-9
SEGMENT_PATTERNS = [
    0b1111110,  # 0
    0b0110000,  # 1
    0b1101101,  # 2
    0b1111001,  # 3
    0b0110011,  # 4
    0b1011011,  # 5
    0b1011111,  # 6
    0b1110000,  # 7
    0b1111111,  # 8
    0b1111011,  # 9
]

class Display:
    def __init__(self, segment_pins, digit_pins):
        print("Initializing Display")
        # Setup segment pins as outputs
        self.segments = [machine.Pin(pin, machine.Pin.OUT) for pin in segment_pins]
        # Setup digit select pins as outputs
        self.digits = [machine.Pin(pin, machine.Pin.OUT) for pin in digit_pins]
        print("Display Initialized")
        
    def display_digit(self, digit, position):
        """Display a single digit on the 7-segment display."""

        # Turn off all digits
        for d in self.digits:
            d.value(1)

        

        
        # Turn on correct segments for the digit
        pattern = SEGMENT_PATTERNS[digit]
        for i, seg in enumerate(self.segments):
            seg.value((pattern >> i) & 1)
        
        # Turn on the correct digit
        self.digits[position].value(0)

    def show_number(self, number):
        """Display a 2-digit number on the 7-segment display."""

        # Ensure number is two digits
        number = max(0, min(99, int(number)))

        # Display tens digit
        self.display_digit(number // 10, 0)
        time.sleep_ms(5)
        
        # Display ones digit
        self.display_digit(number % 10, 1)
        time.sleep_ms(5)


def main():
    print("Starting main function")
    
    # Initialize HX711
    hx = HX711(dout=16, pd_sck=17)
    
    # Calibration: 
    # 1. First, get the offset with no weight
    hx.set_offset(0)  # You'll need to measure this precisely
    
    # 2. Then calibrate the reference unit with a known weight
    hx.set_reference_unit(420)  # This value depends on your specific load cell
    
    # Initialize display
    display = Display(SEGMENT_PINS, DIGIT_PINS)
    
    # Initialize alarm components
    buzzer = machine.Pin(14, machine.Pin.OUT)
    alarm_led = machine.Pin(15, machine.Pin.OUT)
    
    print("Entering main loop")
    while True:
        try:
            # Read weight
            weight = abs(hx.read_long())
            
            # Display weight (limited to 99 for 2-digit display)
            display_weight = min(int(weight), 99)
            display.show_number(display_weight)
            
            # Alarm if weight exceeds 200kg
            print(f"Current weight: {weight}")
            if weight > 25:
                # Sound buzzer and light LED
                buzzer.on()
                alarm_led.on()
                print("ALARM: Weight exceeds 25kg!")
            else:
                # Turn off alarm
                buzzer.off()
                alarm_led.off()
            
            # Small delay to prevent overwhelming the system
            time.sleep_ms(100)
        
        except Exception as e:
            # Basic error handling
            print("Error reading weight:", e)
            time.sleep_ms(500)

# Run the main program
print("Script loaded. Ready to run.")
if __name__ == '__main__':
    main()
```
---
## ➡️ Prochaines Étapes
---
## 📂 Documents Annexes
![Screenshot 2025-03-09 174849](https://github.com/user-attachments/assets/e406ebef-c8a9-4732-9a10-38aea4e8657f)
[DataSheet du Microcontroler](https://datasheets.raspberrypi.com/pico/pico-datasheet.pdf)

[Procédure de test](https://lien_vers_fichier/).


