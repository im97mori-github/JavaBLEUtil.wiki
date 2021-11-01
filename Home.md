1. [Usage overview](#Usage-overview)
1. [Advertising data class](#Advertising-data-class)
    1. [Construct from byte array](#Construct-from-byte-array)
    1. [Advertising data class features](#Advertising-data-class-features)
    1. [Using with Android](#Using-with-Android)
1. Descriptor data class
1. Characteristic data class
1. Constant defination
1. Utility class

# Usage overview
It is a library that can generate data classes from Advertising, Descriptor, and Characteristic data (byte arrays).

In the case of Descriptor and Characteristic data classes, it is also possible to generate data classes from constructors that have parameters based on the target data structure as arguments.

It is also possible to generate byte array data to be handled by BLE from the generated data class (whether generated from a byte array or a parameter).

In addition, various constants and data conversion processes used when generating data classes and referencing data are also included in the library.

# Advertising data class
Extended Inquiry Response (EIR), Advertising Data (AD), Scan Response Data (SRD), and Additional Response Data (SRD) as described in Supplement to the Bluetooth Core Specification Revision: v10. ), and Additional 
Controller Advertising Data (ACAD). 
(Data Types used only in OOB are not supported.)

## Construct from byte array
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

## Using with Android
For use on Android, it is convenient to use a dedicated data class library that [implements the Parcerable interface](https://github.com/im97mori-github/AndroidBLEUtil/blob/master/advertising/src/main/java/org/im97mori/ble/advertising/ManufacturerSpecificDataAndroid.java). The child library also includes the ability to parse byte arrays handed over from Android's BLE function.

See [https://github.com/im97mori-github/AndroidBLEUtil](https://github.com/im97mori-github/AndroidBLEUtil).
