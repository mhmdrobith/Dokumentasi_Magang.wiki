Automatic Fish Feeder
===
Pendahuluan
---
Automatic Fish Feeder merupakan alat untuk memberi makan ikan secara otomatis pada interval waktu tertentu. Waktu pemberian makan ditentukan oleh pengguna. Sistem timer dibuat secara digital dan sistem pemberian makan secara mekanik.

Spesifikasi yang diinginkan:
- Fish feeder dapat memberi makan dalam interval waktu yang berbeda
- Memilki indikator waktu
- Memilki aplikasi untuk mengatur dan melihat jadwal
- Mendeteksi saat makanan habis

Spesifikasi Teknis yang Diharapkan
- Dapat berjalan menggunakan sumber daya matahari 24/7
- Dapat menghentikan waktu charging secara otomatis
- Mencegah terjadinya makanan yang terbuang
- Mampu melontarkan makanan di jarak yang diinginkan
- Mampu dikontrol secara nirkabel via aplikasi pada smartphone

Spesifikasi Product
---
- Prototype 1
     - Chipset             : ESP-WROOM-32
     - Bluetooth Version   : Bluetooth 4.2/BLE
     - Voltage             : 16 V
     - Battery             : Li-Po 2100mAH 3.7 V
     - Playing Duration    : 24/7 With Solar Panel Charger
     - Controller          : Manual And Mobile Application
     - Range               :
    


Komponen
---
- Modul RTC DS3231
![](https://i.imgur.com/1ZBhYlE.png)
    Spesifikasi:
    * Vin: 5V
    * Protokol Komunikasi: I2C
    * Vmax Pada SDA,SCL : Vcc +0.3 V
    * Operating Temperature : -45℃ to 80℃

    
    
- Motor Driver L298N
![](https://i.imgur.com/J1IeeNk.png)
    Spesifikasi:
    * Driver Chip : Double H Bridge L298N
    * Motor Supply Voltage (Maximum): 46V
    * Motor Supply Current (Maximum): 2A
    * Logic Voltage: 5V
    * Driver Voltage: 5-35V
    * Driver Current:2A
    * Logical Current:0-36mA
    * Maximum Power (W): 25W
- Motor Servo S3003
![](https://i.imgur.com/lSs8BvR.png)
    Spesifikasi:
    * Speed : 0.23 sec/60°  4.8V; 0.19 sec/60°  6V
    * Torque: 44 oz-in (3.2 kg-cm)  4.8V; 57 oz-in (4.1 kg-cm) 6V
    * Connector: "J" type with approx. 5 in lead
    
- ESP32 Devkit V1
![](https://i.imgur.com/jtU22Em.png)
    Spesifikasi:
    * Microcontroller: Tensilica 32-bit Single-/Dual-core CPU Xtensa LX6
    * Operating Voltage : 3.3 V
    * Vin = 7 - 12 V
    * Digital I/O Pins (DIO): 25
    * Analog Input Pins (ADC): 6
    * Analog Outputs Pins (DAC): 2
    * UARTs: 3
    * SPIs: 2
    * I2Cs: 3
    * Flash Memory: 4 MB
    * SRAM: 520 KB
    * Clock Speed: 240 Mhz
    * Wi-Fi: IEEE 802.11 b/g/n/e/i
    * Wi-FI Security : WEP or WPA/WPA2 authentication, or open networks


- Solar Charger Battery 3.7V 9000mAh
![](https://i.imgur.com/X08ZtcL.png)


- Holder 18650 Battery
![](https://i.imgur.com/lPH719i.png)

- Solar Panel 18V
![](https://i.imgur.com/HzmhpmP.png)

- LCD 16x2 I2C
![](https://i.imgur.com/fYxvo1N.png)
    Spesifikasi:
    * Display Capacity : 16 Character x 2 row
    * Display Color : Yellow 
    * Character size: 2.95 mm wide x 4.35 mm high.
    * Character pixels: 5 W x 7 H.
    * Voltage requirements: 5 VDC +/- 0.5V.
    * Current requirements: 2 mA @ 5 VDC.


- Motor DC 12V 1000 RPM
![](https://i.imgur.com/umqHjXL.png)
Spesifikasi:
    * Operating Voltage : 6 - 15 V
    * Nominal Voltage : 12 V 
    * Free-run speed at 12 V: 1000 RPM
    * Free-run current at 12 V: 120 mA
    * Stall current at 12 V: 1.2 A
    * Stall torque at 12 V: 1.52 kg.cm
    * Gear ratio: 1:10
    * Reductor size: 19 mm
    * Weight: 177g

- Stepdown Mini
![](https://i.imgur.com/uknZG9g.png)
Spesifikasi:
    * Vin : 4.75 -23 VDC
    * Vout : 1 – 17 VDC
    * Efficiency : 95% (5Vin, 3.3Vout ~200mA output)
    * switching frequency : 340kHz 
    * Voltage regulation : 2.5%
    * Load regulation : 0.5 %
    * Operating Temperature : -45℃ to 80℃

Flow Chart
---
- **Prototype 1**
    
    ![](https://i.imgur.com/tCJMiau.png)

    Saat sistem diaktifkan, mula-mula akan dilakukan inisialisasi awal pada module RTC DS3231, Timer Interrupt, Motor Servo S3003 dan motor Driver L298N. Jika sistem baru digunakan pertama kali, maka sistem akan meminta user untuk memasukkan input jadwal waktu pemberian makan. Jika sudah selesai, maka sistem akan menunggu sampai waktu secara real time sama dengan jadwal waktu pemberian makan. Namun, di tengah interval antara jadwal waktu pemberian makan dan waktu secara real time, terdapat pengecekan, dimana jika waktu sudah sesuai, maka sistem akan aktif dengan motor servo akan mendorong makanan, sementara motor DC melontarkan makanan selama kurun waktu yang telah ditentukan dan sistem akan kembali ke kondisi idle. Namun, ketika waktu secara realtime belum sesuai dengan waktu pemberian makan, maka sistem akan mengecek apakah tombol push button untuk mengatur waktu pemberian makan dan kecepatan motor DC ditekan atau tidak. Jika push button ditekan, maka sistem masing-masing akan mengatur ulang jadwal waktu pemberian makan dan mengatur kecepatan motor DC sesuai dengan yang diinginkan oleh user. Jika sudah selesai, maka sistem akan kembali ke kondisi awal, yaitu menunggu waktu sesuai jadwal waktu pemberian makan.

Block Diagram
---
- **Prototype 1**

    ![](https://i.imgur.com/Xp4ih2i.png)

    Pada block diagram di atas, Batterai dan Solar Charger berperan sebagai supply, dimana nantinya akan menjadi supply bagi motor DC dan akan diturunkan menggunakan stepdown mini menjadi 6V dan 3,3V. Input 6V nantinya akan menjadi supply bagi motor servo S3003 dan IC LM7805. Output dari LM7805 nantinya akan menyuply sebagian besar komponen yang tersedia pada sistem ini, di antaranya adalah ESP32 Devkit V1, RTC DS3231, LCD 16x2 i2c dan Input Logic L298N. Sementara itu, supply 3,3V berfungsi sebagai pull up. ESP32 merupakan otak dari sistem yang nantinya akan memproses input waktu pemberian jadwal dengan waktu secara real time dari RTC. Jika input waktu sudah sesuai dengan waktu dari RTC, maka Buzzer akan berbunyi sebagai indikator serta Motor DC & Motor Servo akan bergerak.

Desain Graphical User Interface
---
- **GUI Dekstop V1.0 with Windows Form App (.Net Framework) C#**
    Pada gui di sini, user bisa mengontrol waktu pemberian makan dan kecepatan motor DC. Selain itu, pada GUI ini user juga bisa mengetahui jadwal pemberian makan sebelumnya ketika hendak mempertimbangkan untuk mengubah jadwal waktu makan.
    
    
    ![](https://i.imgur.com/cZSSN5A.png)
    
- **GUI Dekstop V2.0 with Windows Form App (.Net Framework) C#**
    Pada GUI di sini, user bisa mengontrol mode pemberian makan. Terdapat 2 mode pemberian makan pada GUI di sini, yaitu mode berdasarkan waktu pada RTC dan mode berdasarkan kelipatan waktu. Pada mode berdasarkan waktu RTC, user bisa mengatur jadwal pemberian makan sebanyak sepuluh kali, sementara pada mode kelipatan, user max bisa memberikan makan per 24 jam sekali. Selain itu, pada GUI ini user juga bisa mengatur kecepatan motor DC dalam satuan persen dan berapa banyak makanan yang akan diberikan dalam satuan Kg setiap kali sudah mencapai jadwal pemberian makan. Terdapat juga fitur reset setting pada GUI ini ketika user hendak mengatur ulang setting jadwal pemberian makan.
    
    
    ![](https://i.imgur.com/7Puq3Lv.png)


Manual Book Komunikasi Serial
---
- **Communication Protocol**
    - UART/Serial
    - Baudrate = 9600
    - Parity bit = Null
    - Data bits = 8
    - Stop bits = 1
    
- **Output Format**
    Each frame contains 8 bytes (hex):
    
    | Number of Byte | Value        | Parameters                 |
    | --------       | --------     | --------                   |
    | Byte 1         | 0xFF         | Header Flag 1              |
    | Byte 2         | 0xFE         | Header Flag 2              |
    | Byte 3         | 0x00 - 0xFF  | Hour RTC                   |
    | Byte 4         | 0x00 - 0xFF  | Minute RTC                 |
    | Byte 5         | 0x00 - 0xFF  | Second RTC                 |
    | Byte 6         | 0x00 - 0xFF  | Weekday RTC                |
    | Byte 7         | 0x00 - 0xFF  | Day RTC                    |
    | Byte 8         | 0x00 - 0xFF  | Month RTC                  |
    | Byte 9         | 0x00 - 0xFF  | Low Byte Year RTC          |
    | Byte 10        | 0x00 - 0xFF  | High Byte Year RTC         |
    | Byte 11        | 0x00 - 0xFF  | Eat Index                  |
    | Byte 12        | 0x00 - 0xFF  | Intens Time Mode           |
    | Byte 13        | 0x00 - 0xFF  | Intens Multiple Mode       |
    | Byte 14        | 0x00 - 0xFF  | Speed                      |
    | Byte 15        | 0x00 - 0xFF  | Food Multiple              |
    | Byte 16        | 0x00 - 0xFF  | Low Byte Min Food Weight   |
    | Byte 17        | 0x00 - 0xFF  | High Byte Min Food Weight  |
    | Byte 18        | 0x00 - 0xFF  | Eat Hour 1                 |
    | Byte 19        | 0x00 - 0xFF  | Eat Minute 1               |
    | Byte 20        | 0x00 - 0xFF  | Eat Hour 2                 |
    | Byte 21        | 0x00 - 0xFF  | Eat Minute 2               |
    | Byte 22        | 0x00 - 0xFF  | Eat Hour 3                 |
    | Byte 23        | 0x00 - 0xFF  | Eat Minute 3               |
    | Byte 24        | 0x00 - 0xFF  | Eat Hour 4                 |
    | Byte 25        | 0x00 - 0xFF  | Eat Minute 4               |
    | Byte 26        | 0x00 - 0xFF  | Eat Hour 5                 |
    | Byte 27        | 0x00 - 0xFF  | Eat Minute 5               |
    | Byte 28        | 0x00 - 0xFF  | Eat Hour 6                 |
    | Byte 29        | 0x00 - 0xFF  | Eat Minute 6               |
    | Byte 30        | 0x00 - 0xFF  | Eat Hour 7                 |
    | Byte 31        | 0x00 - 0xFF  | Eat Minute 7               |
    | Byte 32        | 0x00 - 0xFF  | Eat Hour 8                 |
    | Byte 33        | 0x00 - 0xFF  | Eat Minute 8               |
    | Byte 34        | 0x00 - 0xFF  | Eat Hour 9                 |
    | Byte 35        | 0x00 - 0xFF  | Eat Minute 9               |
    | Byte 36        | 0x00 - 0xFF  | Eat Hour 10                |
    | Byte 37        | 0x00 - 0xFF  | Eat Minute 10              |
    | Byte 38        | 0xA0         | End Flag                   |

- **Commands**
    Each frame contains 8 bytes (hex):
    | Number of Byte | Value (Hex)  | Parameters           | Value (Dec)      |
    | --------       | --------     | --------             | --------         |
    | Byte 1         | 0xFF         | Header Flag 1        | 255              |
    | Byte 2         | 0xFE         | Header Flag 2        | 254              |
    | Byte 3         | 0x00 - 0x64  | Speed                | 0 - 100          |
    | Byte 4         | 0x00 - 0x01  | Eat Index*           | 0 - 1            |
    | Byte 5         | 0x01 - 0x0A  | Intens Time Mode     | 1 - 10           |
    | Byte 6         | 0x01 - 0x18  | Intens Multiple Mode | 1 - 24           |
    | Byte 7         | 0x01 - 0x96  | Food Multiple*       | 1 - 150          |
    | Byte 8         | 0x00 - 0x17  | Eat Hour 1           | 0 - 23           |
    | Byte 9         | 0x00 - 0x3B  | Eat Minute 1         | 0 - 59           |
    | Byte 10        | 0x00 - 0x17  | Eat Hour 2           | 0 - 23           |
    | Byte 11        | 0x00 - 0x3B  | Eat Minute 2         | 0 - 59           |
    | Byte 12        | 0x00 - 0x17  | Eat Hour 3           | 0 - 23           |
    | Byte 13        | 0x00 - 0x3B  | Eat Minute 3         | 0 - 59           |
    | Byte 14        | 0x00 - 0x17  | Eat Hour 4           | 0 - 23           |
    | Byte 15        | 0x00 - 0x3B  | Eat Minute 4         | 0 - 59           |
    | Byte 16        | 0x00 - 0x17  | Eat Hour 5           | 0 - 23           |
    | Byte 17        | 0x00 - 0x3B  | Eat Minute 5         | 0 - 59           |
    | Byte 18        | 0x00 - 0x17  | Eat Hour 6           | 0 - 23           |
    | Byte 19        | 0x00 - 0x3B  | Eat Minute 6         | 0 - 59           |
    | Byte 20        | 0x00 - 0x17  | Eat Hour 7           | 0 - 23           |
    | Byte 21        | 0x00 - 0x3B  | Eat Minute 7         | 0 - 59           |
    | Byte 22        | 0x00 - 0x17  | Eat Hour 8           | 0 - 23           |
    | Byte 23        | 0x00 - 0x3B  | Eat Minute 8         | 0 - 59           |
    | Byte 24        | 0x00 - 0x17  | Eat Hour 9           | 0 - 23           |
    | Byte 25        | 0x00 - 0x3B  | Eat Minute 9         | 0 - 59           |
    | Byte 26        | 0x00 - 0x17  | Eat Hour 10          | 0 - 23           |
    | Byte 27        | 0x00 - 0x3B  | Eat Minute 10        | 0 - 59           |
    | Byte 28        | 0xA0         | End Flag             | 160              |


    *Nb. Ketika Eat Index = 0, maka mode pemberian makan adalah Time Mode. Namun, jika Eat Index = 1, maka mode pemberian makan adalah Multiple Mode.
    
    
- **Calculation Method**
    Year = ((HIGH Byte << 8) | LOW Byte);
    Min Food Weight = ((HIGH Byte << 8) | LOW Byte) / 10;
    
- **Example Data Output**
    Given the following data :
    ***[0xFF,0xFE,0x0A,0x38,0x28,0x04,0x09,0x02,0xE7,0x07,0x00,0x02,0x01,0x46,0x19,0xF4,0x01,0x03,0x00,0x00,0x08,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0xA0]***
 
     Means:
     * Time RTC = 10 : 56 : 40
     * Date RTC = Kamis, 9 Februari 2023
     * Speed = 70 %
     * Food Multiple = 25
     * Min Food Weight = 500 Gram
     * Food Weight = 12,5 Kg
     * Eat Mode = Time Mode
     * Time Mode Intens = 2 Kali
     * Multiple Mode Intens = Per 1 Jam Sekali
     * Schedule 1 = 03 : 00
     * Schedule 2 = 00 : 08
     * Schedule 3 = 00 : 00
     * Schedule 4 = 00 : 00
     * Schedule 5 = 00 : 00
     * Schedule 6 = 00 : 00
     * Schedule 7 = 00 : 00
     * Schedule 8 = 00 : 00
     * Schedule 9 = 00 : 00
     * Schedule 10 = 00 : 00

- **Example Data Command**
    Given the following data : 
    ***[0xFF,0xFE,0x46,0x00,0x04,0x01,0x07,0x06,0x00,0x0C,0x0A,0x12,0x28,0x00,0x1E,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,,0xA0]***
    
    Means:
    * Speed = 70 %
    * Eat Mode = Time Mode
    * Time Mode Intens = 4 Kali
    * Multiple Mode Intens = Per 1 Jam Sekali
    * Food Multiple = 7
    * Min Food Weight = 500 Gram
    * Food Weight = 3,5 Kg
    * Schedule 1 = 06 : 00
    * Schedule 2 = 12 : 10
    * Schedule 3 = 18 : 40
    * Schedule 4 = 00 : 30
    * Schedule 5 = 00 : 00
    * Schedule 6 = 00 : 00
    * Schedule 7 = 00 : 00
    * Schedule 8 = 00 : 00
    * Schedule 9 = 00 : 00
    * Schedule 10 = 00 : 00
     
- **Example Program**
    ```
    void Receive_DataHex(Stream *serialport){
        static uint8_t sBuffer[40], sIndex = 0, sCount = 0, sStatus = 0;
        uint8_t sData;

        while (serialport->available()){
            sData = serialport->read();
            if (sStatus == 0){
                if(sData == 0xFF) sStatus = 1;
            }
            else if (sStatus == 1){
                if (sData == 0xFE){ 
                    sStatus = 2; sIndex = 0; sCount = 35; 
                }
                else sStatus = 0;
            }
            else if (sStatus == 2){
                sBuffer[sIndex] = sData;
                if (sIndex == sCount){
                    if (sBuffer[sIndex] == 0xA0){
                        Hour = sBuffer[0];
                        Minute = sBuffer[1];
                        Second = sBuffer[2];
                        WeekDay = sBuffer[3];
                        Day = sBuffer[4];
                        Month = sBuffer[5];
                        Year = (sBuffer[7] << 8) | sBuffer[6];

                        eat_Index = sBuffer[8];
                        eat_Time_Intens = sBuffer[9];
                        eat_Multiple_Intens = sBuffer[10];
                        Speed = sBuffer[11];
                        food_Multiple = sBuffer[12];
                        food_min_weight = (float)((sBuffer[14] << 8) | sBuffer[13]) / 10;

                        eat_Hour[0] = sBuffer[15]; eat_Minute[0] = sBuffer[16];
                        eat_Hour[1] = sBuffer[17]; eat_Minute[1] = sBuffer[18];
                        eat_Hour[2] = sBuffer[19]; eat_Minute[2] = sBuffer[20];
                        eat_Hour[3] = sBuffer[21]; eat_Minute[3] = sBuffer[22];
                        eat_Hour[4] = sBuffer[23]; eat_Minute[4] = sBuffer[24];
                        eat_Hour[5] = sBuffer[25]; eat_Minute[5] = sBuffer[26];
                        eat_Hour[6] = sBuffer[27]; eat_Minute[6] = sBuffer[28];
                        eat_Hour[7] = sBuffer[29]; eat_Minute[7] = sBuffer[30];
                        eat_Hour[8] = sBuffer[31]; eat_Minute[8] = sBuffer[32];
                        eat_Hour[9] = sBuffer[33]; eat_Minute[9] = sBuffer[34];
                    }
                    sStatus=0;
                }
                sIndex++;
            }
        }
    }        
    ```
    

Desain Skematik & PCB
---
- **PCB Mainboard Fish Feeder dan Slave Button**
    Fitur yang tersedia:
    * Bisa mengetahui Waktu secara real time
    * Bisa mengetahui rentang waktu pemberian makan berikutnya
    * Bisa mengatur kecepatan dan waktu pemberian makan secara langsung pada hardware dengan menggunakan push button
    * Terdapat 3 Molex yang bisa digunakan untuk sensor maupun aktuator lain
    * Terdapat Bluetooth Low Energy yang bisa digunakan untuk memonitor data dari Smartphone maupun Dekstop
    * Terdapat 1 pin serial yang bisa digunakan untuk mengambil dari PCB slave yang lain

    Komponen yang digunakan:
    * ESP32 Devkit V1
    * Stepdown Mini
    * Module RTC
    * Motor Driver L298N
    * LM7805
    * Fuse mini 10 A
    * Buzzer
    * Push Button
    * LCD 16x2 i2c
    
    Spesifikasi:

    | Symbol   | Parameters | Value    | Unit     |
    | -------- | --------   | -------- | -------- |
    | Power | Power Supply | 24 | V |
    | Vin | Supply ESP32 Devkit V1 | 5 | V |
    | Vcc | Supply DS3231, Servo SG90 & LCD 16x2 i2c | 5 | V |
    | Vcc | Supply Servo S3003 | 6 | V |
    | Vcc | Supply Pull UP | 3.3 | V |
    
    
    Skematik Main Board Versi 1.0
    ![Skematik](https://i.imgur.com/821IkCL.png)

    3D Animation Design PCB Main Board Versi 1.0
    ![](https://i.imgur.com/gnmkIU0.png)

    Skematik Slave Push Button Versi 1.0
    ![](https://i.imgur.com/kzyXZmv.png)

    3D Animation Design PCB Push Button Versi 1.0
    ![](https://i.imgur.com/dO4MnD5.png)

- **PCB MPPT Solar Panel**
    - Skematik MPPT Solar Panel
        ![](https://i.imgur.com/HMbxmoN.png)

    - 3D Animation MPPT Solar Panel
        ![](https://i.imgur.com/1V2SUW7.png)

Progres
---
- **Progres 1 (Test Program Komponen yang akan digunakan)**
    [Percobaan membaca module RTC DS3231](https://drive.google.com/open?id=1-3j9BPT-8iqqAjfjkEtRi4QcU0_hQH1n&authuser=dokumentasikpptxirka%40gmail.com&usp=drive_fs)
    [Percobaan menggerakkan motor servo S3003](https://drive.google.com/file/d/1-OUgIwmrTfGQpWyufhYKw3F58_f6JRyI/view?usp=share_link)
    
    
- **Progress 2 (Test Spesifikasi Motor)**
    [Demo simulasi prototype 1 dengan Motor DC 12V 1000 RPM (1)](https://drive.google.com/file/d/1tRCKR9ZbZfbniKLaGdR7W4DXwJmzD3OH/view?usp=sharing)
    [Demo simulasi prototype 1 dengan Motor DC 12V 1000 RPM (2)](https://drive.google.com/file/d/1biUwa8Qh5wK2zrU3FFqZeHw-puE_5E-5/view?usp=sharing)
    
    
    Data Hasil Percobaan:
    Pada percobaan kali ini, motor DC yang digunakan adalah motor DC dengan supply 12 V dan RPM sebesar 1000 dengan menggunakan desain mekanik dari prototype pertama. Namun, kendala pada percobaan kali ini adalah makanan tidak bisa terlontar dengan tinggi. Rata - rata makanan terlontar ke arah depan, sehingga jarak max. yang dicapai pada percobaan kali ini adalah hasil pantulan makanan beberapa kali sebelum berhenti di jarak maximum.
    - 12.88 Volt 0.68 A, Range Max. 340 Cm
    - 23.95 Volt 1.45 A, Range :
        - Clockwise Range 744 Cm 
        - Counter Clockwise Range 345 Cm


- **Progress 3(Membuat Prototype v2.0)**
    
    Pada prototype v2.0, actuator yang digunakan sebagai pelempar tidak lagi menggunakan motor DC, tetapi menggunakan compressor. Adanya compressor di sini dimaksudkan untuk bisa mendorong pakan sejauh 7 - 15 m yang sebelumnya tidak bisa dilakukan oleh Motor DC secara optimal. Selain itu, untuk mengatur ketinggian yang bisa dicapai saat pelemparan pakan, bisa diatur dengan memperbesar sudut selang pelemparan menggunakan motor servo.
    
    Pada prototype ini juga, user juga bisa memberikan seberapa banyak pakan secara manual dalam satuan gram. Hal ini tergambar pada mekanisme silinder 2 katup yang berada di antara tempat penampungan pakan dan tempat pakan yang akan dilontarkan. Silinder di sini dibuat untuk bisa menampung 100 gram bahan pakan.
    
    Sistem kerja dari silinder ini adalah, ketika hendak mengisi silinder, maka katup bawah akan tertutup selama 3 detik. Jika sudah mencapai 3 detik, maka katup atas akan tertutup kembali, sementara katup bawah akan terbuka. Jika user menginginkan per hari ada 1 KG pakan yang diberikan, maka mekanisme ini akan berjalan sebanyak 10 kali.
    
    Pada sistem ini, juga terdapat sensor berat yang digunakan untuk mengecek tempat penampungan pakan masih terisi apa tidak. Jika dalam keadaan terisi, maka sistem akan memberi tahu user untuk mengisi ulang pakan.
    
    Komponen & bahan tambahan yang digunakan:
    - Compressor
    - Blower
    - Module Relay
    - Sensor Berat
    
    Desain Tampilan
    ![](https://i.imgur.com/nPAOZ8N.png)
    ![](https://i.imgur.com/jqI1Yin.png)
    ![](https://i.imgur.com/9jsL5sV.png)
    ![](https://i.imgur.com/Gb0VYJ6.png)

- **Progress 4(Mencoba komponen pada Board PCB)**
    Pada progress ini, kami mencoba beberapa komponen yang tersedia, di antaranya terdapat komponen RTC DS3231, Motor DC dan Driver Motor L298N, Motor Servo s3003, Blower dan Driver ESC, serta push button dan LCD I2C 16x2. Berikut beberapa dokumentasi yang telah kami coba.
    - [Percobaan mengontrol Blower dengan PWM pada board PCB](https://drive.google.com/file/d/1ZpdDl4Y9UK1yKipfwCH_pa8sHp6whnRL/view?usp=share_link)
    - [Percobaan menggerakkan motor DC Pada board PCB](https://drive.google.com/file/d/1a8Ba1NjGO5zQ6zdSJwYSqWafxRuRU5Hm/view?usp=share_link)
    - [Percobaan menggerakkan motor Servo pada board PCB](https://drive.google.com/file/d/1aAhbwALXxE44km4Lp7KCFBVoU42iUpBg/view?usp=share_link)
    - [Percobaan mengakses RTC DS3231 pada board PCB](https://drive.google.com/file/d/1aCM3mUdEiZBAKcUxe0ZHqBtfAHRP5wQ2/view?usp=share_link)

- **Progress 5(Membuat algoritma Mode Manual)**
    Untuk mode manual pada project ini, kami menggunakan algoritma state machine sebagaimana berikut:
    ![](https://i.imgur.com/feZ9DgZ.png)
    
    [Percobaan Mode Manual dengan Push Button](https://youtu.be/N2SbQ9C6rYI)
    
- **Progress 6(Membuat algoritma Mode Nirkabel dan Manual Book Komunikasi Serial)**
    Untuk mode Nirkabel, kami menggunakan software Visual Studio Community 2022 untuk membuat tampilan GUI pada dekstop dengan menggunakan Windows Form Apps (.Net Framework) C#. Pada GUI ini, user bisa mengetahui data yang telah disetting sebelumnya serta bisa menyetting ulang data yang diinginkan, meliputi mode pemberian makan, jumlah pakan yang akan diberikan dan kecepatan motor DC.
    
    [Percobaan Mode Nirkabel dengan GUI V2.0](https://youtu.be/_fM7Z5Yi21Y)
    
    Nb. Pada Eat Index, ketika bernilai 0, maka Eat Mode adalah Time Mode, sementara ketika berniliai 1, Eat Mode adalah Multiple Mode.

- **Progress 7(Percobaan Algoritma Pemberian Makan Berdasarkan RTC)**
    Pada percobaan ini, algoritma yang kami pakai perbandingan dari intensitas waktu pemberian sebagaimana berikut:
    ```
    (2^intensitas)-1 And (1<<(x)) = 1<<(x)    dengan 0 <= x < 10
    ```
    Jika hasilnya adalah True, maka sistem akan mengecek, apakah Input Jam dan Input Menitnya sudah sama dengan RTC. Jika sudah maka system akan menyala selama waktu yang diinginkan, pada percobaan ini, system menyala selama 30 detik. Berikut algoritmanya pada flowchart:
    ![](https://i.imgur.com/qFwJe2O.png)


    Dokumentasi:
    [Percobaan Pemberian Makan Berdasarkan RTC](https://youtu.be/qBcyc8h_Oyc)

    Example Program:
    ```
    uint16_t Get_Binner(uint8_t Pangkat){
        return (uint16_t)(pow(2, Pangkat) - 1);
    }

    void Task4_Update(void){
        if ((eat_Index == 0) && (Change_System == 1)){
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(1) )) == (1 << TIME_INTENS(1))){
                if ((Hour == eat_Hour[TIME_INTENS(1)]) && (Minute == eat_Minute[TIME_INTENS(1)]) && (Second < 5)){ 
                    Status_System = 1; 
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(2))) == (1 << TIME_INTENS(2))){
                if ((Hour == eat_Hour[TIME_INTENS(2)]) && (Minute == eat_Minute[TIME_INTENS(2)]) && (Second < 5)){ 
                    Status_System = 1; 
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(3))) == (1 << TIME_INTENS(3))){
                if ((Hour == eat_Hour[TIME_INTENS(3)]) && (Minute == eat_Minute[TIME_INTENS(3)]) && (Second < 5)){ 
                    Status_System = 1; 
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(4))) == (1 << TIME_INTENS(4))){
                if ((Hour == eat_Hour[TIME_INTENS(4)]) && (Minute == eat_Minute[TIME_INTENS(4)]) && (Second < 5)){ 
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(5))) == (1 << TIME_INTENS(5))){
                if ((Hour == eat_Hour[TIME_INTENS(5)]) && (Minute == eat_Minute[TIME_INTENS(5)]) && (Second < 5)){
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(6))) == (1 << TIME_INTENS(6))){
                if ((Hour == eat_Hour[TIME_INTENS(6)]) && (Minute == eat_Minute[TIME_INTENS(6)]) && (Second < 5)){
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(7))) == (1 << TIME_INTENS(7))){
                if ((Hour == eat_Hour[TIME_INTENS(7)]) && (Minute == eat_Minute[TIME_INTENS(7)]) && (Second < 5)){
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(8))) == (1 << TIME_INTENS(8))){
                if ((Hour == eat_Hour[TIME_INTENS(8)]) && (Minute == eat_Minute[TIME_INTENS(8)]) && (Second < 5)){
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(9))) == (1 << TIME_INTENS(9))){
                if ((Hour == eat_Hour[TIME_INTENS(9)]) && (Minute == eat_Minute[TIME_INTENS(9)]) && (Second < 5)){
                    Status_System = 1;
                }
            }
            if ((Get_Binner(eat_Time_Intens) & (1 << TIME_INTENS(10))) == (1 << TIME_INTENS(10))){
                if ((Hour == eat_Hour[TIME_INTENS(10)]) && (Minute == eat_Minute[TIME_INTENS(10)]) && (Second < 5)){
                    Status_System = 1;
                }
            }   
        }
    }
    ```
- **Progress 8(Percobaan Algoritma Pemberian Makan Berdasarkan Kelipatan Jam Mode 1)**
    Pada percobaan pemberian makan berdasarkan kelipatan jam, kami membuatnya sebagaimana perhitungan jam pada umumnya. Terdapat 3 variables pada percobaan ini, yaitu Second, Minute, dan Hour. Mula-mula, variable second di-decrament. ketika nilainya lebih besar dari 59, maka variable second akan sama dengan 0 dan variable minute di-decrement. Jika nilai variable minute nantinya juga sudah melebihi 59, maka nilai variable minute sama dengan 0 dan variable hour di-decrement. Jika nilai variable hour sudah sesuai dengan nilai dari intensitas pemberian makan per berapa jam sekali, maka system akan hidup dan nilai dari ketiga variable tadi direset. Berikut Diagram bloknya pada flowchart:
    
    ![](https://i.imgur.com/gvv0ovi.png)
    
    Dokumentasi:
    
    [Percobaan Pemberian Makan Berdasarkan Kelipatan Jam](https://youtu.be/-SreT_X-xOE)
    
    Example Program:
    ```
    void Task3_Update(void){
        static uint16_t sSecond=0, sMinute=0, sHour=0;
        if ((eat_Index == 1) && (Change_System == 1)){
            if (++sSecond > 59){
                sSecond = 0;
                if (++sMinute > 59){ 
                    sMinute = 0;
                    if (++sHour > 23){ sHour = 0; }
                }
            }

            if (sHour >= eat_Multiple_Intens){
                Status_System = 1; sSecond = 0; sMinute = 0; sHour = 0;
            }
        }
    }
    ```
    
- **Progress 9(Percobaan Algoritma Pemberian Makan Berdasarkan Kelipatan Jam Mode 2)**
    Selain itu, pada pemberian makan berdasarkan kelipatan jam, kita juga mencoba menggunakan algoritma yang lain. Terdapat 3 variable pada algoritma ini, yaitu sHour, last_sHour, sIndex. Dimana ketika mode pemberian makan beralih ke Multiple Mode, maka pertama kali, variable last_sHour akan sama dengan nilai dari variable Hour dari RTC. Selanjutnya, ketika nilai Hour dari RTC tidak sama dengan nilai dari variable last_sHour, maka nilai last_sHour akan sama dengan nilai Hour dari RTC, dan variable sHour akan di-decrament. Jika nilai dari variable sHour lebih besar atau sama dengan nilai dari intensitas pada multiple mode, maka system akan hidup dan variable sHour direset. Berikut blok diagramnya pada flowchart:
    
    ![](https://i.imgur.com/PkewjaR.png)


    
    Dokumentasi:
    
    [Percobaan 2 Pemberian Makan Berdasarkan Kelipatan Jam](https://youtu.be/jmlNcdh-80I)
    
    Example Program:
    ```
    void Task3_Update(void){
        static uint16_t sHour = 0, last_sHour, sIndex = 0;
        if ((eat_Index == 1) && (Mode_System == 0)){
            if (sIndex == 0){
                last_sHour = Hour; sIndex = 1;
            }
            else if (sIndex == 1){
                if (Hour != last_sHour){
                    last_sHour = Hour; ++sHour;
                }

                if (sHour >= eat_Multiple_Intens){
                    sHour = 0; Status_System = 1;
                }
            }
        }
    }
    ```

- **Progress 10(Percobaan Integrasi Program Mode Manual dan Nirkabel)**
    Pada dasarnya, test Integrasi di sini adalah kumpulan dari test mode manual, mode nirkabel dan percobaan pemberian makan berdasarkan RTC maupun berdasarkan Kelipatan Jam. Namun, yang hanya kami bisa coba di sini hanyalah saat percobaan pemberian makan berdasarkan RTC, dikarenakan pada mode pemberian makan berdasarkan kelipatan jam, waktu yang diperlukan lumayan lama. Berikut hasil dokumentasinya:
    
    [Percobaan Integrasi Program Mode Manual dan Nirkabel](https://youtu.be/xzYjV7Cehq4)
    
- **Progress 11(Percobaan di Lapangan dengan Mekanik Prototype v1.0)**
    pada percobaan ini kami mencoba mendemokan hasil project yang telah kami buat di lapangan menggunakan mekanik Prototype v1.0. Berikut hasil dokumentasi hasil percobaan yang telah kami lakukan:
    
    [Dokumentasi Percobaan 1 Fish Feeder](https://youtu.be/kbuxjtrCv2Y)
    [Dokumentasi Percobaan 2 Fish Feeder](https://youtu.be/t_HVExxKNp4)
    
- **Progress 12(Percobaan Simulasi Skematik MPPT Solar Charger)**
    Pada percobaan ini kami mencoba mensimulasikan skematik kami pada software proteus versi 8.12. Komponen yang kami coba pada percobaan kali ini di antaranya terdapat P-Mosfet IRF9530, BJT NPN 2N2222, Dioda Schottky, Resitor, Induktor dan Capacitor. Selain itu, untuk mengetahui besaran nilai tegangan dan arus pada rangkaian, kami menggunakan osilloskop dan multimeter. Berikut hasil dokumentasinya:
    
    [Percobaan Simulasi Rangkaian MPPT Solar Charger](https://youtu.be/6kXMWswze7E)
    
    Gambar Skematik Rangkaian Simulasi
    ![](https://i.imgur.com/qAcK3ox.png)

    
- **Progress 13(Percobaan Bluetooth Low Energy)**
    Pada percobaan ini, kami bermaksud untuk mencoba BLE sebagai opsi lain bagi project Automatic Fish Feeder yang pada program sebelumnya masih menggunakan Bluetooth Classic. Dengan adanya Fitur BLE ini, dimaksudkan agar supaya daya yang digunakan oleh ESP32 menjadi jauh lebih sedikit dari pada sebelumnya yang masih menggunakan mode bluetooth classic.
    
    Listing Program:
    ```
    #include <Arduino.h>
    #include <BLEDevice.h>
    #include <BLEServer.h>
    #include <BLEUtils.h>
    #include <BLE2902.h>

    BLEServer *pServer=NULL;
    BLECharacteristic *pTxCharacteristic;

    bool deviceConnected=false;
    bool oldDeviceConnected=false;
    uint8_t txValue[21];

    char data[1000];
    uint16_t Year,Min_Food;
    uint8_t Hour,Minute,Second,Weekday,Day,Month;
    uint8_t SCH_Index,Time_In,Multiple_In,Speed,Food_Mul;
    uint8_t Time_H[10],Time_M[10];

    #define SERVICE_UUID           "6E400001-B5A3-F393-E0A9-E50E24DCCA9E" // UART service UUID
    #define CHARACTERISTIC_UUID_RX "6E400002-B5A3-F393-E0A9-E50E24DCCA9E"
    #define CHARACTERISTIC_UUID_TX "6E400003-B5A3-F393-E0A9-E50E24DCCA9E"

    class MyServerCallbacks: public BLEServerCallbacks {
        void onConnect(BLEServer* pServer) {
          deviceConnected=true;
        };

        void onDisconnect(BLEServer* pServer) {
          deviceConnected=false;
        }
    };

    class MyCallbacks: public BLECharacteristicCallbacks{
        void onWrite(BLECharacteristic *pCharacteristic){
            static uint8_t sStatus=0;
            std::string rxValue = pCharacteristic->getValue();

            if(rxValue.length() > 0) {
                for (int i = 0; i < rxValue.length(); i++){
                    if((sStatus==0)&&(rxValue[0]==0xFF)){sStatus=1;}
                    else if((sStatus==1)&&(rxValue[1]==0xFE)){sStatus=2;}
                    else if((sStatus==2)&&(rxValue[5]==0xA0)){
                        txValue[0]=rxValue[2];
                        txValue[1]=rxValue[3];
                        txValue[2]=rxValue[4];
                        sStatus=0;
                    }
                    else{sStatus=0;}

                    Serial.write(rxValue[i]);
                }
            }
        }
    };

    void setup() {
        if(!Serial.available()) Serial.begin(115200);

        BLEDevice::init("Fish Feeder");                                 // Create the BLE Device
        pServer = BLEDevice::createServer();                            // Create the BLE Server
        pServer->setCallbacks(new MyServerCallbacks());
        BLEService *pService = pServer->createService(SERVICE_UUID);    // Create the BLE Service

        pTxCharacteristic = pService->createCharacteristic(             // Create a BLE Characteristic
                                                CHARACTERISTIC_UUID_TX,
                                                BLECharacteristic::PROPERTY_NOTIFY
                                            );
        pTxCharacteristic->addDescriptor(new BLE2902());

        BLECharacteristic * pRxCharacteristic = pService->createCharacteristic(
                                                    CHARACTERISTIC_UUID_RX,
                                                    BLECharacteristic::PROPERTY_WRITE
                                                );
        pRxCharacteristic->setCallbacks(new MyCallbacks());

        pService->start();                                              // Start the service
        pServer->getAdvertising()->start();                             // Start advertising
        Serial.println("Waiting a client connection to notify...");
    }

    void loop() {
        if(deviceConnected){
            sprintf(data,"%d|%d|%d\n",(int)txValue[0],(int)txValue[1],(int)txValue[2]);
            pTxCharacteristic->setValue(data);
            pTxCharacteristic->notify();             // bluetooth stack will go into congestion, if too many packets are sent
        }

        if(!deviceConnected&&oldDeviceConnected){    // disconnecting
            pServer->startAdvertising();             // restart advertising
            Serial.println("start advertising");
            oldDeviceConnected=deviceConnected;
        }

        if (deviceConnected&&!oldDeviceConnected){   // connecting
            oldDeviceConnected=deviceConnected;      // do stuff here on connecting
        }
    }
    ```
    
    Dokumentasi:
    [Percobaan BLE ESP32 Test Parsing Data](https://youtu.be/dIfI7KTfjOk)
    [Percobaan BLE ESP32 Sesuai Manual Book](https://youtube.com/shorts/M8E3rLukBIw?feature=share)
    
    
- **Progress 14(Percobaan 1 MPPT Solar Charger)**
    Pada percobaan ini kammi mencoba 
    
- **Progress 15**


    
Kode Program
---

[Kumpulan Program](https://)

**Percobaan Menggerakkan Motor DC**
```
#include <Arduino.h>

#define Res         10
#define Freq        10000

#define PinIn1A     10
#define PinIn2A     9
#define PinEnA      11

#define PinIn1B     13
#define PinIn2B     12
#define PinEnB      14

void Motor1(int16_t pwm){   
    if(pwm>=0){
        digitalWrite(PinIn1A,1); digitalWrite(PinIn2A,0); ledcWrite(1,pwm);
    }
    else{
        digitalWrite(PinIn1A,0); digitalWrite(PinIn2A,1); ledcWrite(1,-pwm);
    }
}

void Motor2(int16_t pwm){   
    if(pwm>=0){
        digitalWrite(PinIn1B,1); digitalWrite(PinIn2B,0); ledcWrite(2,pwm);
    }
    else{
        digitalWrite(PinIn1B,0); digitalWrite(PinIn2B,1); ledcWrite(2,-pwm);
    }
}

void setup() {
    pinMode(PinIn1A,OUTPUT); pinMode(PinIn2A,OUTPUT);
    ledcSetup(1,Freq,Res); ledcAttachPin(PinEnA,1);
    pinMode(PinIn1B,OUTPUT); pinMode(PinIn2B,OUTPUT);
    ledcSetup(2,Freq,Res); ledcAttachPin(PinEnB,2);
}

void loop() {
    Motor1(500);
    delay(1000);
    Motor1(-450);
    delay(1000);
}
```

**Percobaan Menggerakkan Motor Servo**
```
#include <Arduino.h>
#include <ESP32Servo.h>

Servo myservo;
#define pinServo  13

void setup() {
    ESP32PWM::allocateTimer(0);
    ESP32PWM::allocateTimer(1);
    ESP32PWM::allocateTimer(2);
    ESP32PWM::allocateTimer(3);
    myservo.setPeriodHertz(50);
    myservo.attach(pinServo,500,2400);
}

void loop() {
    static uint8_t count=0,status=0;
    static unsigned long lastTime=0;

    if(millis()-lastTime>=10){
        if(status==0){
            myservo.write(180);     //-- CCW
            if(count++>=200){
                status=1;
                count=0;
            }
        }
        else if(status==1){
            myservo.write(90);      //-- Stop
            if(count++>=100){
                status=2;
                count=0;
            }
        }
        else if(status==2){
            myservo.write(0);       //-- CW
            if(count++>=200){
                status=0;
                count=0;
            }
        }
        lastTime=millis();
    }
}
```

**Percobaan Membaca RTC DS3231**
```
#include <Arduino.h>
#include <SPI.h>
#include <Wire.h>
#include <RTClib.h>

RTC_DS3231 rtc;

char daysOfTheWeek[7][12]={"Minggu","Senin","Selasa","Rabu","Kamis","Jum'at","Sabtu"};
char monthOfTheYear[12][12]={"Januari","Februari","Maret","April","Mei","Juni","Juli","Agustus","September","Oktober","November","Desember"};

uint16_t years;
uint8_t days,months,weekdays;
uint8_t seconds,minutes,hours;

void readDatenTime(void){
    DateTime now=rtc.now();
    seconds=now.second();
    minutes=now.minute();
    hours=now.hour();
    days=now.day();
    months=now.month();
    years=now.year();
    weekdays=now.dayOfTheWeek();
}

void printDatenTime(Stream *serialport){
    serialport->print(hours);
    serialport->print(":");
    serialport->print(minutes);
    serialport->print(":");
    serialport->print(seconds);
    serialport->print(" | ");
    serialport->print(daysOfTheWeek[weekdays]);
    serialport->print(", ");
    serialport->print(days);
    serialport->print(" ");
    serialport->print(monthOfTheYear[months-1]);
    serialport->print(" ");
    serialport->println(years);
}

void setup(){
    if(!Serial.available()) Serial.begin(9600);
    if(!rtc.begin()){
        Serial.println("Couldn't find RTC");
        while(!rtc.begin()){Serial.println("Waiting RTC Connected");}
    }
}

void loop(){
    readDatenTime();
    printDatenTime(&Serial);
}
```

**Percobaan Mengontrol Blower menggunakan PWM**
```
#include <Arduino.h>

#define PWM     5

int PWM_Value=0;
int receiveData[4]={0,0,0,0};

void Receive_DataTerminal(Stream *serialport){
    static char buffer[200];
    static unsigned long lastMillis=0;
    static uint8_t sCount=0,sValidation=0,sIndex=0;

    while (serialport->available()){
        uint8_t sData=serialport->read();
        
        if(sData=='#'){
            sValidation=1; sIndex=0; sCount=0;            
        }
        else if(sValidation){
            buffer[sIndex]=sData;
            
            if(sData==','){
                for(int clrIndex=0;clrIndex<200;clrIndex++){
                    buffer[clrIndex]=' ';
                }
                sIndex=0; sCount++;
            }
            else if((sCount>4)||(sData==';')){
                sIndex=0; sCount=0; sValidation=0;
            }
            else{
                receiveData[sCount]=atoi(buffer);
            }
            sIndex++;
        }
    }
    if(millis()-lastMillis>=100){
        PWM_Value=receiveData[1];
        
        lastMillis=millis();
    }
}

void setup(){
    if(Serial.available()) Serial.begin(9600);

    ledcSetup(1,50000,10); ledcAttachPin(PWM,1);
}

void loop(){
    Receive_DataTerminal(&Serial);
    if(PWM_Value>1023)      PWM_Value=1023;
    else if(PWM_Value<0)    PWM_Value=0;
    ledcWrite(1,PWM_Value);
    Serial.println(PWM_Value);
}
```

**Percobaan Timer Interrupt**
```
#include <Arduino.h>

hw_timer_s *timer1=NULL;

int count;

void IRAM_ATTR onTimer1(){
    count++;
}

void setup(){
    if(!Serial.available()) Serial.begin(9600);

    /* Use 1st timer of 4 */
    /* 1 tick take 1/(80MHZ/80) = 1us so we set divider 80 and count up */
    timer1=timerBegin(0,80,true);
    
    /* Attach onTimer function to our timer */
    timerAttachInterrupt(timer1,onTimer1,true);
    
    /* Set alarm to call onTimer function every second 1 tick is 1us
    => 1 second is 1000000us */
    /* Repeat the alarm (third parameter) */
    timerAlarmWrite(timer1,1000000,true);
    
    /* Start an alarm */
    timerAlarmEnable(timer1);
}

void loop(){
    Serial.println(count);
}
```

**Percobaan Multi Task dengan Timer Interrupt**
```
#include <Arduino.h>

hw_timer_s *timer1=NULL;

uint8_t Timer_Add_Task(void (* pFunction)(void), uint16_t Delay, uint16_t Periode);
uint8_t Timer_Delete_Task(const uint8_t TASK_INDEX);
void Timer_Dispatch_Tasks(void);
void Timer_Update(void);

/*
 * Declaration of SCH
 */

#define SCH_MAX_TASKS 4
#define RETURN_NORMAL 0
#define RETURN_ERROR  1

typedef struct{
    void (* pTask)(void);
    uint16_t Delay;
    uint16_t Period;
    uint16_t RunMe;
} sTask;

uint8_t Error_code_G;
sTask SCH_TASK_G[SCH_MAX_TASKS];

// --Error code
#define ERROR_SCH_TOO_MANY_TASKS      (1)
#define ERROR_SCH_CANNOT_DELETE_TASK  (2)

/*
 * Write Code Here
 */

int count1,count2;

void Task1_Update(void){
    // count1++;
    Serial.print("1. Count 1: ");
    Serial.println(count1++);
}

void Task2_Update(void){
    // count2++;
    Serial.print("2. Count 2: ");
    Serial.println(count2++);
}

void Task3_Update(void){
    Serial.print(count1);
    Serial.print("\t");
    Serial.println(count2);
}

void IRAM_ATTR onTimer1(){
    Timer_Update();
}

void setup(){
    if(!Serial.available()) Serial.begin(9600);

    timer1=timerBegin(0,80,true);
    timerAttachInterrupt(timer1,onTimer1,true);
    timerAlarmWrite(timer1,1000,true);
    timerAlarmEnable(timer1);

    Timer_Add_Task(Task1_Update,0,1000);
    Timer_Add_Task(Task2_Update,0,2000);
    // Timer_Add_Task(Task3_Update,0,10);
}

void loop(){
  Timer_Dispatch_Tasks();
}

/*
 * Multi Tasking Setting
 */

uint8_t Timer_Add_Task(void (* pFunction)(void), uint16_t Delay, uint16_t Periode){
    uint8_t Index=0;

    while ((SCH_TASK_G[Index].pTask!=0)&&(Index<SCH_MAX_TASKS)){
        Index++;
    }

    if(Index==SCH_MAX_TASKS){
        Error_code_G=ERROR_SCH_TOO_MANY_TASKS;
        return SCH_MAX_TASKS;
    }

    SCH_TASK_G[Index].pTask=pFunction;
    SCH_TASK_G[Index].Delay=Delay+1;
    SCH_TASK_G[Index].Period=Periode;
    SCH_TASK_G[Index].RunMe=0;

    return Index;
}

uint8_t Timer_Delete_Task(const uint8_t TASK_INDEX){
    unsigned char Return_Code;

    if(SCH_TASK_G[TASK_INDEX].pTask==0){
        Error_code_G=ERROR_SCH_CANNOT_DELETE_TASK;
        Return_Code=RETURN_ERROR;
    }
    else{
        Return_Code=RETURN_NORMAL;
    }

    SCH_TASK_G[TASK_INDEX].pTask=0x0000;
    SCH_TASK_G[TASK_INDEX].Delay=0;
    SCH_TASK_G[TASK_INDEX].Period=0;
    SCH_TASK_G[TASK_INDEX].RunMe=0;

    return Return_Code;
}

void Timer_Dispatch_Tasks(void){
    uint8_t Index;

    for(Index=0;Index<SCH_MAX_TASKS;Index++){
        if(SCH_TASK_G[Index].RunMe>0){
            (*SCH_TASK_G[Index].pTask)();
            SCH_TASK_G[Index].RunMe--;

            if(SCH_TASK_G[Index].Period==0){
                Timer_Delete_Task(Index);
            }
        }
    }
}

void Timer_Update(void){
    uint8_t Index;

    for(Index=0;Index<SCH_MAX_TASKS;Index++){
        if(SCH_TASK_G[Index].pTask){
            if(--SCH_TASK_G[Index].Delay==0){
                SCH_TASK_G[Index].RunMe++;
                if(SCH_TASK_G[Index].Period){
                    SCH_TASK_G[Index].Delay=SCH_TASK_G[Index].Period;
                }
            }
        }
    }
}
```

**Percobaan EEPROM**
```
#include <Arduino.h>
#include <EEPROM.h>
#include <BluetoothSerial.h>

BluetoothSerial SERIALBT;

#define EEPROM_SIZE         100
#define EEPROM_VALUE_H(X)   (X+0)
#define EEPROM_VALUE_L(X)   (X+10)


uint8_t Value_EEPROM=0;
int16_t Value[10],Read_Value[10];
int receiveData[4]={0,0,0,0};

typedef union{
    uint16_t d16u; int16_t d16; uint8_t d8[2];
}d16Bit;

int16_t Parse_2_Int16(uint8_t sData1,uint8_t sData2){
    d16Bit BUFF16BIT;
    BUFF16BIT.d8[1]=sData1; BUFF16BIT.d8[0]=sData2;
    return BUFF16BIT.d16;
}

void Receive_DataTerminal(Stream *serialport){
    static char buffer[200];
    static unsigned long lastMillis=0;
    static uint8_t sCount=0,sValidation=0,sIndex=0;
    
    while (serialport->available()){
        uint8_t sData=serialport->read();
        
        if(sData=='#'){
            sValidation=1; sIndex=0; sCount=0;            
        }
        else if(sValidation){
            buffer[sIndex]=sData;
            
            if(sData==','){
                for(int clrIndex=0;clrIndex<200;clrIndex++){
                    buffer[clrIndex]=' ';
                }
                sIndex=0; sCount++;
            }
            else if((sCount>4)||(sData==';')){
                sIndex=0; sCount=0; sValidation=0;
            }
            else{
                receiveData[sCount]=atoi(buffer);
            }
            sIndex++;
        }
    }
    if(millis()-lastMillis>=100){
        Value[0]=receiveData[1];
        Value[1]=receiveData[2];
        Value[2]=receiveData[3];
        
        lastMillis=millis();
    }
}

void EEPROM_Saved(int EEPROM_Addres,uint8_t EEPROM_Value){
    EEPROM.write(EEPROM_Addres,EEPROM_Value);
    EEPROM.commit();
}

void setup(){
    if(!Serial.available()) Serial.begin(9600);
    if(!SERIALBT.available()) SERIALBT.begin("Test");

    EEPROM.begin(EEPROM_SIZE);
    receiveData[1] = (int)Parse_2_Int16(EEPROM.read(EEPROM_VALUE_H(0)),EEPROM.read(EEPROM_VALUE_L(0)));
    receiveData[2] = (int)Parse_2_Int16(EEPROM.read(EEPROM_VALUE_H(1)),EEPROM.read(EEPROM_VALUE_L(1)));
    receiveData[3] = (int)Parse_2_Int16(EEPROM.read(EEPROM_VALUE_H(2)),EEPROM.read(EEPROM_VALUE_L(2)));
}

void loop(){
    static uint32_t last_Millis=0;

    Receive_DataTerminal(&Serial);

    Serial.print(Value[0]);
    Serial.print(" | ");
    Serial.print(Value[1]);
    Serial.print(" | ");
    Serial.println(Value[2]);

    if(millis()-last_Millis>=5000){
        EEPROM_Saved(EEPROM_VALUE_H(0),(Value[0]>>8)); EEPROM_Saved(EEPROM_VALUE_L(0),(Value[0]&0xFF));
        EEPROM_Saved(EEPROM_VALUE_H(1),(Value[1]>>8)); EEPROM_Saved(EEPROM_VALUE_L(1),(Value[1]&0xFF));
        EEPROM_Saved(EEPROM_VALUE_H(2),(Value[2]>>8)); EEPROM_Saved(EEPROM_VALUE_L(2),(Value[2]&0xFF));
        last_Millis=millis();
    }
}
```