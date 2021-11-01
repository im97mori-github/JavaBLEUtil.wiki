1. [Usage overview](#Usage-overview)
1. [Advertising data class](#Advertising-data-class)
    1. [Construct from byte array](#Construct-from-byte-array-advertising)
    1. [Advertising data class features](#Advertising-data-class-features)
1. [Descriptor data class](#Descriptor-data-class)
    1. [Construct from byte array](#Construct-from-byte-array-descriptor)
    1. [Construct from parameters](#Construct-from-parameters-descriptor)
    1. [Descriptor data class features](#Descriptor-data-class-features)
1. [Characteristic data class](#Characteristic-data-class)
1. [Constant defination](#Constant-defination)
1. [Utility class](#Utility-class)
1. [Using with Android](#Using-with-Android)

# Usage overview
It is a library that can generate data classes from Advertising, Descriptor, and Characteristic data (byte arrays).

In the case of Descriptor and Characteristic data classes, it is also possible to generate data classes from constructors that have parameters based on the target data structure as arguments.

It is also possible to generate byte array data to be handled by BLE from the generated data class (whether generated from a byte array or a parameter).

In addition, various constants and data conversion processes used when generating data classes and referencing data are also included in the library.

# Advertising data class
Extended Inquiry Response (EIR), Advertising Data (AD), Scan Response Data (SRD), and Additional Response Data (SRD) as described in Supplement to the Bluetooth Core Specification Revision: v10. ), and Additional 
Controller Advertising Data (ACAD). 
(Data Types used only in OOB are not supported.)

## <a name="Construct-from-byte-array-advertising"/>Construct from byte array
The constructor requires three arguments.
The first argument is a byte array of the Advertising Data itself.
The second argument is an offset that indicates the position of the target Advertising Data in the byte array; since Advertising Data often consists of multiple concatenated pieces of data, the offset specifies at which position the data is to be contrasted.
The third is the length of the data.

If we apply these to the expression based on Bluetooth Core Specification v5.3 Vol 3, Part C 11.1, we get

The first argument is Data

The second argument is the start position of Ad Structure N.

The third argument is the first octet of data in Ad Structure N.

## Advertising data class features
The Advertising data class has getLength(), getDataType() and getBytes() methods. From these methods, the following data can be obtained.

getLength() Data length indicated by the 1st octet of AD Structure N
getDataType() Data Type indicated by the 2nd octet of AD Structure N
getBytes() byte array of AD Structure N itself

In addition, it is possible to acquire the unique parameter information corresponding to each Data Type.
For example, if it is [Manufacturer Specific Data](https://github.com/im97mori-github/JavaBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/ManufacturerSpecificData.java) (Data Type 0xFF)

getCompanyIdentifier() Company Identifier Code

getCompanyName() Company name corresponding to the above ID

The following methods are defined to retrieve information such as

# Descriptor data class
All types of Descriptors are supported.(from 16-bit UUID Numbers Document.pdf Revision Date: 2021-10-01)

## <a name="Construct-from-byte-array-descriptor"/>Construct from byte array
The constructor takes a byte array as an argument, and unlike the Advetising data class, it is not designed to handle continuous data, so it always reads data from the beginning of the byte array passed in.

## <a name="Construct-from-parameters-descriptor"/>Construct from parameters
The data class of a Descriptor may have a Constructor that corresponds to the parameters corresponding to the target Descriptor.

For example, the data class of ValidRange defines a Constructor with two arguments: lowerInclusiveValue and upperInclusiveValue.

## Descriptor data class features
The Descriptor data class defines the getBytes() method. It generates the same data that is passed to the constructor with a byte array as argument. (It also works for instances created from constructors that take parameters as arguments.)

You can also get the unique parameter information corresponding to each Descriptor.

# Characteristic data class
Out of a total of 326 Characteristic types, 169 have been implemented.

It has the same functionality as the Descriptor data class.

In some data classes with a similar data structure, some methods are grouped together in the Utility class.
If you don't see the functionality you are looking for in the data class, try looking in the [core package](https://github.com/im97mori-github/JavaBLEUtil/tree/master/characteristic/core/src/main/java/org/im97mori/ble/characteristic/core).

# Constant defination
The values defined in the following specifications are defined as constants.

* Appearance Values.pdf Revision Date: 2021­04­20
* 16-bit UUID Numbers Document.pdf Revision Date: 2021-10-01
* Generic Access Profile.pdf Revision Date: 2021-07-13
* Core Specification v5.3 Vol 3 Part F 3.4.1 Revision Date: 2021-07-13
* Supplement to the Bluetooth Core Specification v10 Part B 1.2 Revision Date: 2021-07-13
* URI Scheme Name String Mapping.pdf Revision Date: 2021-05-14
* https://www.bluetooth.com/specifications/assigned-numbers/company-identifiers/ at 2021-10-19

# Utility class
The processes commonly used by the entire BLE and multiple Characteristic are grouped into several Utility classes.

The most representative of these is the [BLEUtils](https://github.com/im97mori-github/JavaBLEUtil/blob/master/core/utils/src/main/java/org/im97mori/ble/BLEUtils.java) class.
This class supports most of the formats defined in Format Types.pdf Revision Date: 2021-05-14.
(The accuracy of the values is not guaranteed for formats that are not fully compatible with Java's internal data format.)

See [core utilities](https://github.com/im97mori-github/JavaBLEUtil/tree/master/core/utils/src/main/java/org/im97mori/ble) and [characteristic utilities](https://github.com/im97mori-github/JavaBLEUtil/tree/master/characteristic/core/src/main/java/org/im97mori/ble/characteristic/core) for other utilities.

# <a name="Using-with-Android"/>Using with Android
For use on Android, it is convenient to use a dedicated data class library that [implements the Parcerable interface](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/ManufacturerSpecificDataAndroid.java). The child library also includes the ability to parse byte arrays handed over from Android's BLE function.

See [https://github.com/im97mori-github/AndroidBLEUtil](https://github.com/im97mori-github/AndroidBLEUtil).
