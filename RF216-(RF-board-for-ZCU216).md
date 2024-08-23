## port mapping between RF216 ports and ZCU216:

ADC and DAC port numbers are as labeled on the boards. The mapping between the boards and the front panel is arbitrary because you can run the cables however you want; it's probably good practice to run the cables straight-through to avoid remapping the port numbers.

### ADCs
from looking at "Board2Board_ADC" page of main board schematic

* 0 (first card, port 0): 225_0
* 1 (first card, port 1): 225_1
* 2 (second card, port 0): 225_2
* 3 (second card, port 1): 225_3
* 4 (third card, port 0): 226_0
* 5 (third card, port 1): 226_1
* 6 (fourth card, port 0): 226_2
* 7 (fourth card, port 1): 226_3

### DACs
from looking at "Board2Board_DAC" page of main board schematic

* 0 (first card, port 0): 228_0
* 1 (first card, port 1): 228_1
* 2 (first card, port 2): 228_2
* 3 (first card, port 3): 228_3
* 4 (second card, port 0): 229_0
* 5 (second card, port 1): 229_1
* 6 (second card, port 2): 229_2
* 7 (second card, port 3): 229_3
* 8 (third card, port 0): 230_0
* 9 (third card, port 1): 230_1
* A (third card, port 2): 230_2
* B (third card, port 3): 230_3
* C (fourth card, port 0): 231_0
* D (fourth card, port 1): 231_1
* E (fourth card, port 2): 231_2
* F (fourth card, port 3): 231_3