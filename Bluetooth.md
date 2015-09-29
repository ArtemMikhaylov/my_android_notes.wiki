BLE - блютус, который жрет мало энергии (сейчас пожалуй актуально использовать только его)

* http://developer.android.com/guide/topics/connectivity/bluetooth-le.html

вместо http://developer.android.com/guide/topics/connectivity/bluetooth.html

* **Generic Attribute Profile (GATT)** —The GATT profile is a general specification for sending and receiving short pieces of data known as "attributes" over a BLE link.

* Note that a device can implement more than one profile.

* **Attribute Protocol (ATT)** —GATT is built on top of the Attribute Protocol (ATT).

*  it uses as few bytes as possible. Each attribute is uniquely identified by a Universally Unique Identifier (UUID), which is a standardized 128-bit format for a string ID used to uniquely identify information. The attributes transported by ATT are formatted as characteristics and services.

* **Characteristic**  - contains a single value and 0-n descriptors
* **Descriptor** - describe a characteristic value. For example, a descriptor might specify a human-readable description...
* **Service** - collection of characteristics. For example, you could have a service called "Heart Rate Monitor" that includes characteristics such as "heart rate measurement." You can find a list of existing GATT-based profiles and services on https://www.bluetooth.org/en-us/specification/adopted-specifications.

Roles and Responsibilities

* Central vs. peripheral. This applies to the BLE connection itself. The device in the central role scans, looking for advertisement, and the device in the peripheral role makes the advertisement.

* GATT server vs. GATT client. This determines how two devices talk to each other once they've established the connection.  (Server is giving, client is recieving)

* `BluetoothAdapter` - is required for any and all Bluetooth activity. There's one Bluetooth adapter for the entire system

```java
final BluetoothManager bluetoothManager =
        (BluetoothManager) getSystemService(Context.BLUETOOTH_SERVICE);
mBluetoothAdapter = bluetoothManager.getAdapter();
```
```java
if (mBluetoothAdapter == null || !mBluetoothAdapter.isEnabled()) {
    Intent enableBtIntent = new Intent(BluetoothAdapter.ACTION_REQUEST_ENABLE);
    startActivityForResult(enableBtIntent, REQUEST_ENABLE_BT);
}
```