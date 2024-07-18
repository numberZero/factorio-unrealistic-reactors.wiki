A simple test setup:
![test1.png](https://github.com/user-attachments/assets/961a58c1-e25f-4ef4-8d7b-517047de670e)
[Blueprint](https://github.com/user-attachments/files/16288507/test1.blueprint.txt)

The pump is used to measure power (due to how heat exchangers work, 1 MW = 10.3 water/second), which should match what the reactors display (in sum), which should match the expected power at given conditions.

### Special stuff to test
* Neighbor bonus. The difference between reactors side-by-side, connected, disconnected.
* ECCS interference. If reactors are placed side-by-side, at the very least hot water might flow where it shouldn’t, reducing cooling efficiency.