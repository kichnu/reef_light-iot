
Hardware — lampa
ElementDaneZasilanie24VModuł WiFi/MCU (oryginalny)CBU (Tuya, BK7231) — do usunięciaLED driver5× HI7001 (SOP-8), sterowanie PWM aktywne HIGHInterfejs6 padów po każdej stronie PCB, parami zewarteWentylator (oryginalny)2-pin, 12V ON/OFFStep-down dla wentylatoraOC5864 (24V→12V, EN aktywny HIGH)
Mapa sygnałów PCB
P6  / C  → Blue    (2× HI7001 równolegle, 100Ω)
P7  / B  → Magenta (100Ω)
P8  / A  → White   (100Ω)
P26 / D  → Green   (100Ω)
P24      → EN OC5864 — zostawić na stałe HIGH (10kΩ do 3.3V)
3.3V     → zasilanie XIAO
GND      → masa wspólna
Podłączenie XIAO ESP32-C3
D0 → 100Ω → Blue
D1 → 100Ω → Magenta
D2 → 100Ω → White
D3 → 100Ω → Green
D4 → 1kΩ  → PWM wentylatora (pin 4, 25kHz)
D6 → ADC  → NTC 10kΩ (dzielnik z 10kΩ do 3.3V)
12V stałe → wentylator pin 2 (z OC5864, EN=HIGH na stałe)
HI7001 — parametry sterowania
PWM HIGH → LED świeci
PWM LOW  → LED wyłączony
Logika 3.3V kompatybilna bezpośrednio
Częstotliwość: 1kHz–10kHz (typowo)
Rozdzielczość: 10–12 bit wystarczy
Wentylator — wymiana na 4-pin PWM 60mm
Pin 1: GND
Pin 2: 12V (z OC5864)
Pin 3: TACH (opcjonalnie D5)
Pin 4: PWM 25kHz z D4
Logika termiczna (szkielet)
cpp// Piny
#define PWM_BLUE    D0
#define PWM_MAGENTA D1
#define PWM_WHITE   D2
#define PWM_GREEN   D3
#define PWM_FAN     D4
#define ADC_NTC     D6

// Krzywa wentylatora
uint8_t fanCurve(float t) {
    if (t < 35) return 0;
    if (t < 40) return 30;
    if (t < 60) return map(t, 40, 60, 30, 100);
    return 100;
}

// NTC odczyt (NTC 3950, 10kΩ, Rref=10kΩ)
float readTemp() {
    int raw = analogRead(ADC_NTC);
    float R = 10000.0 * raw / (4095.0 - raw);
    float T = 1.0 / (log(R/10000.0)/3950.0 + 1.0/298.15) - 273.15;
    return T;
}