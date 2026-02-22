Podsumowanie techniczne — curve_editor v2

Interpolacja
Akima spline — zastąpił Fritsch-Carlson (monotone cubic) ze względu na bardziej lokalny charakter zmian. Tangenta w każdym węźle wyznaczana jako ważona średnia czterech sąsiednich nachyleń, gdzie wagi faworyzują bliższe segmenty. Efekt: modyfikacja punktu praktycznie nie wpływa na krzywą oddaloną o 2+ węzły.
Zabezpieczenia numeryczne:

scalanie punktów bliżej niż 2 minuty (near-duplicate merge)
guard na dzielenie przez zero (dt < 1e-9 → d = 0)
eliminacja 0 * Infinity = NaN przez skalowanie przez 3/h zamiast przez d[i]
fallback na interpolację liniową gdy evalSpline zwróci NaN/Inf
rozszerzone tablice nachyleń o 2 wirtualne punkty na krańcach (odbicie lustrzane) dla poprawnych tangent brzegowych


Model danych
Jawne punkty kontrolne {t: minuty 0–1440, v: 0–100} z dwoma nieusuwalnymi punktami krańcowymi t=0 i t=1440. Punkty posortowane rosnąco po t.

Lokalny RDP cleanup
Uruchamiany po każdym ▲▼. Iteracyjnie usuwa punkty w oknie ±90 minut od karetki, jeśli ich usunięcie zmienia krzywą o mniej niż ε (konfigurowalne: 1/3/5/10%). Edytowany punkt jest zawsze chroniony. Algorytm restartuje pętlę po każdym usunięciu (tablica się zmienia).
Lazy activation — nowy punkt tworzony przez ▲▼ tylko gdy pozycja t nie jest już zajęta. Jeśli zajęta — edytowany jest istniejący punkt.

Interfejs karetki
Karetka przeciągana po dedykowanym tracku. Mapowanie drag → minuty uwzględnia aktualny zakres widoku [viewStart, viewEnd]. Snap do najbliższego punktu w tolerancji ±8 minut (nie dotyczy punktów krańcowych).

Long-press ▲▼
Mierzony czas między touchstart/mousedown a touchend/mouseup:

krótkie naciśnięcie (< LONG_PRESS_MS = 200ms) → +/- 2%
długie naciśnięcie (≥ 200ms) → +/- 20%

Obsługa zarówno myszy jak i dotyku z preventDefault() eliminującym podwójne zdarzenia.

Przełączanie widoku
Bistabilny button cała doba / okno aktywne. Tryb "okno aktywne" szuka pierwszego i ostatniego punktu z v=0 wewnątrz krańców — jeśli znajdzie co najmniej dwa, ustawia viewStart/viewEnd na ich zakres. Siatka pionowa canvasu dobiera krok automatycznie (30/60/240 minut) zależnie od rozpiętości widoku. Karetka i drag track skalują się do aktywnego zakresu.

Przycisk kasowania ✕
Aktywny (czerwona ramka) tylko gdy karetka jest snapnięta na usuwalnym punkcie. Nieaktywny gdy: brak snapu, punkt krańcowy, lub zostałyby tylko 2 punkty. Wizualnie wyszarzony przez opacity: 0.25.

Stałe konfiguracyjne (góra skryptu)
javascriptconst STEP_NORMAL   = 2      // % — krok normalny
const STEP_LONG     = 20     // % — krok long-press
const LONG_PRESS_MS = 200    // ms — próg long-press (ustalone przez użytkownika)
const SNAP_TOL      = 8      // min — tolerancja snapowania
const RDP_WIN       = 90     // min — okno lokalnego cleanup