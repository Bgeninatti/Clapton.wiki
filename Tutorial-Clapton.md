* Para instalar clapton, una vez clonado el respositorio ejecutar
```
python setup.py install
```

* Para trabajar con mas comodidad instalar ipython

```
pip install ipython
```

# Conectarse con un servidor

* Abrir una consola de ipython

```
ipython
```

* Guardar el IP donde está corriendo el servidor
```
SERVER_IP = '0.0.0.0'
```

* Crear una instancia del cliente TKLan

```python
from ClaptonBase.clients import TKLanClient

cliente = TKLanClient(SERVER_IP)
```

* Crear un paquete, mandarlo y leer la respuesta

```python
from ClaptonBase.containers import Package

paquete = Package(destination=14, function=0)
client.send_package(paquete)
rta = client.recv_response()
print(rta)
```

# Utilidades para paquetes

## Struct

Una librería muy util para trabajar con los paquetes tklan es [struct](https://docs.python.org/3/library/struct.html#format-characters).

Sirve para codificar y decodificar datos binarios. Por ejemplo, para codificar

```python
In [1]: import struct

In [2]: struct.pack('B', 1)
Out[2]: b'\x01'

In [3]: struct.pack('BBB', 1, 2, 3)
Out[3]: b'\x01\x02\x03'``
```

La letra B representa un entero no signado. Para ver todos los tipos referirse a (la documentación de struct)[https://docs.python.org/3/library/struct.html#format-characters]

De manera inversa se pueden decodificar datos binarios

```python
In [1]: import struct

In [2]: struct.unpack('B', b'\x01')
Out[2]: (1,)

In [3]: struct.unpack('BBB', b'\x01\x02\x03')
Out[3]: (1, 2, 3)
```

## Binascii

Muchos datos en clapton se muestran como representaciones de hexadecimales. Por ejemplo

```python
data = 'ff'
```
para convertir este string que representa un binario en hexadecimal se usa la libreria (binascii)[https://docs.python.org/3/library/binascii.html]

```python
In [0]: import binascii

In [1]: binascii.unhexlify('ff')
Out[1]: b'\xff'
```