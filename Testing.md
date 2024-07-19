A simple test setup:
![test1.png](https://github.com/user-attachments/assets/961a58c1-e25f-4ef4-8d7b-517047de670e)
[Blueprint](https://github.com/user-attachments/files/16288507/test1.blueprint.txt)

The pump is used to measure power (due to how heat exchangers work, 1 MW = 10.3 water/second), which should match what the reactors display (in sum), which should match the expected power at given conditions.

### Special stuff to test
* Neighbor bonus. The difference between reactors side-by-side, connected, disconnected.
* ECCS interference. If reactors are placed side-by-side, at the very least hot water might flow where it shouldn’t, reducing cooling efficiency.

### Problems with high power testing
Without control circuity, if you have more heat exchangers than the reactor can actually power, the system reaches a stable equilibrium close to 500°C. But that is a low-power, low-efficiency mode for the reactor. If you don’t have enough exchangers however, each extra watt pushes the system temperature up, and the generated power follows, pushing the temperature further up, and the consequences are pretty clear.

IOW, it’s impossible to reliably maintain high power without control circuity. But such circuity is on/off by nature which interferes with continuous measurement.