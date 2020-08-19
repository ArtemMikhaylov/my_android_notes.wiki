**BLE** - is optimized for small data exchange, which is ideal for applications such as sensors, remote controllers, etc. 
**Classic Bluetooth**, in contrast, quite often is involved in high bandwidth applications such as audio streaming. 

* [Permissions](#permissions)
* [Limitations](#limitations)
* [Experiments](#experiments)

# BLE 

отправляет и принимает short pieces of data known as attributes. The android app can be either a GATT Client or GATT Server depending on the application. 

The GATT server can support a collection of services. You can think of services as different features offered by the device. Each service is uniquely identified by UUID referencable by your application. Under each service, there could be a collection of characteristics which you can perform read or write operations depending on BTLE profile you're working with. For example a Hear Rate Measurement profile.  


* http://developer.android.com/guide/topics/connectivity/bluetooth-le.html

(classic bluetooth http://developer.android.com/guide/topics/connectivity/bluetooth.html)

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
**Finding BLE devices**
```java
// Stops scanning after a pre-defined scan period. (5-10 sec)
            mHandler.postDelayed(new Runnable() {
                @Override
                public void run() {
                    mScanning = false;
                    mBluetoothAdapter.stopLeScan(mLeScanCallback);
                }
            }, SCAN_PERIOD);

            mScanning = true;
            //scanning
            mBluetoothAdapter.startLeScan(mLeScanCallback);
```
```java
private BluetoothAdapter.LeScanCallback mLeScanCallback =
        new BluetoothAdapter.LeScanCallback() {
    @Override
    public void onLeScan(final BluetoothDevice device, int rssi,
            byte[] scanRecord) {
        runOnUiThread(new Runnable() {
           @Override
           public void run() {
               mLeDeviceListAdapter.addDevice(device);
               mLeDeviceListAdapter.notifyDataSetChanged();
           }
       });
   }
};
```
### Connecting to a GATT Server 
```java
//parameters: a Context object, autoConnect (boolean indicating whether to automatically 
//connect to the BLE device as soon as it becomes available),
mBluetoothGatt = device.connectGatt(this, false, mGattCallback);
```
There's a lot of callbacks:
```java
//А.M.: именно сюда приходит вся информация с сервера BLE, mGattaCallbacks в методе connect(...)
//передается параметром при подключении к Gatt серверу через метод mDevice.connectGatt(...)
mGattCallbacks = new BluetoothGattCallback() {
    @Override
    public void onServicesDiscovered(BluetoothGatt g, int stat) {
    }
    @Override
    public void onConnectionStateChange(BluetoothGatt g, int stat, int newState) {
    }
    @Override
    public void onCharacteristicRead(BluetoothGatt g, BluetoothGattCharacteristic c, int stat) {
    }
    @Override
    public void onCharacteristicWrite(BluetoothGatt g, BluetoothGattCharacteristic c, int stat) {
    }
    @Override
    public void onDescriptorRead(BluetoothGatt g, BluetoothGattDescriptor d, int stat) {
    }
    @Override
    public void onDescriptorWrite(BluetoothGatt g, BluetoothGattDescriptor d, int stat) {
    }
    @Override
    public void onReliableWriteCompleted(BluetoothGatt g, int stat) {
    }
    @Override
    public void onReadRemoteRssi(BluetoothGatt g, int rssi, int stat) {
    }
    @Override
    public void onCharacteristicChanged(BluetoothGatt g, BluetoothGattCharacteristic c) {
    }
};
```
Identification by UUID
```java
if (UUID_HEART_RATE_MEASUREMENT.equals(characteristic.getUuid())) {
```
```java
BluetoothGattService gattService
String uuid = gattService.getUuid().toString();
List<BluetoothGattCharacteristic> gattCharacteristics = gattService.getCharacteristics();
```
```java
//Once notifications are enabled for a characteristic, a onCharacteristicChanged(BluetoothGatt, //BluetoothGattCharacteristic) callback will be triggered if the remote device indicates that the given //characteristic has changed.
mBluetoothGatt.setCharacteristicNotification(characteristic, enabled);
...
BluetoothGattDescriptor descriptor = characteristic.getDescriptor(
        UUID.fromString(SampleGattAttributes.CLIENT_CHARACTERISTIC_CONFIG));
descriptor.setValue(BluetoothGattDescriptor.ENABLE_NOTIFICATION_VALUE);
mBluetoothGatt.writeDescriptor(descriptor);
```
Once your app has finished using a BLE device, it should call close() so the system can release resources appropriately:
```java
public void close() {
    if (mBluetoothGatt == null) {
        return;
    }
    mBluetoothGatt.close();
    mBluetoothGatt = null;
}
```
**android developers example**
```java
// A service that interacts with the BLE device via the Android BLE API.
public class BluetoothLeService extends Service {
    private final static String TAG = BluetoothLeService.class.getSimpleName();

    private BluetoothManager mBluetoothManager;
    private BluetoothAdapter mBluetoothAdapter;
    private String mBluetoothDeviceAddress;
    private BluetoothGatt mBluetoothGatt;
    private int mConnectionState = STATE_DISCONNECTED;

    private static final int STATE_DISCONNECTED = 0;
    private static final int STATE_CONNECTING = 1;
    private static final int STATE_CONNECTED = 2;

    public final static String ACTION_GATT_CONNECTED =
            "com.example.bluetooth.le.ACTION_GATT_CONNECTED";
    public final static String ACTION_GATT_DISCONNECTED =
            "com.example.bluetooth.le.ACTION_GATT_DISCONNECTED";
    public final static String ACTION_GATT_SERVICES_DISCOVERED =
            "com.example.bluetooth.le.ACTION_GATT_SERVICES_DISCOVERED";
    public final static String ACTION_DATA_AVAILABLE =
            "com.example.bluetooth.le.ACTION_DATA_AVAILABLE";
    public final static String EXTRA_DATA =
            "com.example.bluetooth.le.EXTRA_DATA";

    public final static UUID UUID_HEART_RATE_MEASUREMENT =
            UUID.fromString(SampleGattAttributes.HEART_RATE_MEASUREMENT);

    // Various callback methods defined by the BLE API.
    private final BluetoothGattCallback mGattCallback =
            new BluetoothGattCallback() {
        @Override
        public void onConnectionStateChange(BluetoothGatt gatt, int status,
                int newState) {
            String intentAction;
            if (newState == BluetoothProfile.STATE_CONNECTED) {
                intentAction = ACTION_GATT_CONNECTED;
                mConnectionState = STATE_CONNECTED;
                broadcastUpdate(intentAction);
                Log.i(TAG, "Connected to GATT server.");
                Log.i(TAG, "Attempting to start service discovery:" +
                        mBluetoothGatt.discoverServices());

            } else if (newState == BluetoothProfile.STATE_DISCONNECTED) {
                intentAction = ACTION_GATT_DISCONNECTED;
                mConnectionState = STATE_DISCONNECTED;
                Log.i(TAG, "Disconnected from GATT server.");
                broadcastUpdate(intentAction);
            }
        }

        @Override
        // New services discovered
        public void onServicesDiscovered(BluetoothGatt gatt, int status) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                broadcastUpdate(ACTION_GATT_SERVICES_DISCOVERED);
            } else {
                Log.w(TAG, "onServicesDiscovered received: " + status);
            }
        }

        @Override
        // Result of a characteristic read operation
        public void onCharacteristicRead(BluetoothGatt gatt,
                BluetoothGattCharacteristic characteristic,
                int status) {
            if (status == BluetoothGatt.GATT_SUCCESS) {
                broadcastUpdate(ACTION_DATA_AVAILABLE, characteristic);
            }
        }
     ...
    };
...
}
```
Note that the data parsing in this section is performed in accordance with the Bluetooth Heart Rate Measurement 
https://developer.bluetooth.org/gatt/characteristics/Pages/CharacteristicViewer.aspx?u=org.bluetooth.characteristic.heart_rate_measurement.xml
```java
private void broadcastUpdate(final String action) {
    final Intent intent = new Intent(action);
    sendBroadcast(intent);
}

private void broadcastUpdate(final String action,
                             final BluetoothGattCharacteristic characteristic) {
    final Intent intent = new Intent(action);

    // This is special handling for the Heart Rate Measurement profile. Data
    // parsing is carried out as per profile specifications.
    if (UUID_HEART_RATE_MEASUREMENT.equals(characteristic.getUuid())) {
        int flag = characteristic.getProperties();
        int format = -1;
        if ((flag & 0x01) != 0) {
            format = BluetoothGattCharacteristic.FORMAT_UINT16;
            Log.d(TAG, "Heart rate format UINT16.");
        } else {
            format = BluetoothGattCharacteristic.FORMAT_UINT8;
            Log.d(TAG, "Heart rate format UINT8.");
        }
        final int heartRate = characteristic.getIntValue(format, 1);
        Log.d(TAG, String.format("Received heart rate: %d", heartRate));
        intent.putExtra(EXTRA_DATA, String.valueOf(heartRate));
    } else {
        // For all other profiles, writes the data formatted in HEX.
        final byte[] data = characteristic.getValue();
        if (data != null && data.length > 0) {
            final StringBuilder stringBuilder = new StringBuilder(data.length);
            for(byte byteChar : data)
                stringBuilder.append(String.format("%02X ", byteChar));
            intent.putExtra(EXTRA_DATA, new String(data) + "\n" +
                    stringBuilder.toString());
        }
    }
    sendBroadcast(intent);
}
```

sdk 23+
Доступ к мак адресам устройств в округе теперь возможен только при сканировании методами `WifiManager.getScanResults()` `BluetoothLeScanner.startScan()` и при запрошенных пермишенах `ACCESS_FINE_LOCATION` или `ACCESS_COARSE_LOCATION`. А вот методы `WifiInfo.getMacAddress()` и `BluetoothAdapter.getAddress()` вернут всегда пустышку 02:00:00:00:00:00. это сделано в целях повышения секьюрности пользователя. 

# Permissions

https://stackoverflow.com/a/58669558/3165400

# Limitations

Characteristic value size, MTU size

* https://stackoverflow.com/questions/38741928/what-is-the-length-limit-for-ble-characteristics
* https://community.cypress.com/thread/14430?start=0&tstart=0
* https://www.oreilly.com/library/view/getting-started-with/9781491900550/ch04.html
* https://interrupt.memfault.com/blog/ble-throughput-primer

**MTU size**
* Default - 23 bytes
* Max by specification - 512 bytes 
* Max ios  - 185 (iOS 10 max)

3 bytes are reserved, the max GATT value can be set as 512-3 byte. 

# Experiments

При операции записи на стороне сервера колбэк отрабатывает,  sendResponse GATT_SUCCESS записывает value в характиристику (т.е. не нужно вызывать в этом случае setValue на характеристике вручную)
```java
/* Server side */
@Override
        public void onCharacteristicWriteRequest(BluetoothDevice device,
                                                 int requestId,
                                                 BluetoothGattCharacteristic characteristic,
                                                 boolean preparedWrite,
                                                 boolean responseNeeded,
                                                 int offset,
                                                 byte[] value) {

mGattServer.sendResponse(device, requestId, BluetoothGatt.GATT_SUCCESS, 0, value);
```

2 нотификации подряд отрабатывают нормально (обе принимаются со стороны Flutter клиента (flutter_blue))
```java
//Server side
mGattServer.notifyCharacteristicChanged(device, characteristic, false);
mGattServer.notifyCharacteristicChanged(device, volumeChar, false);
```

Даже если клиент подписан на изменения, при установке значения в характеристику, он не получит нотификации, необходимо отправить ее в ручную со стороны сервера
```java
/* Server side*/
BluetoothGattCharacteristic volumeChar = mGattServer.getService(BEAR_UUID).getCharacteristic(VOLUME_UUID);
volumeChar.setValue(String.valueOf(currentVolume));
//отправляем нотификацию на девайс
mGattServer.notifyCharacteristicChanged(device, volumeChar, false);
```
При этом если мы обрабатываем запрос на запись по данной характеристике, то в случае ответа с GATT_SUCCESS статусом, вручную уже отправлять нотификацию не нужно (как минимум для flutter blue, listen на хак-ке отработает с новым значением). 
```java
/* server side */
mGattServer.sendResponse(device, requestId, BluetoothGatt.GATT_SUCCESS, 0, value);
```
При этом даже если со стороны Flutter (flutter_blue) клиента мы не подписаны на нотификации
```dart
//подписываеся на обновления
_scenarioChar.setNotifyValue(true);
```
то при отправке ответа мы на flutter клиенте все равно получаем обновление (если слушаем изменения характеристики). 
Но если где то на стороне сервера мы меняем значение хар-ки, и затем отправляем нотификацию устройствам, то в этом случае клиент уже нотификацию не получает, т.е. он должен быть подписан на нотификации. 
