Допустим мы имеем ASN.1 описание структуры SecurityInfos, которая представляет собой набор структур SecurityInfo:

~~~asn1
SecurityInfos ::= SET OF SecurityInfo
SecurityInfo ::= SEQUENCE {
  protocol OBJECT IDENTIFIER,
  requiredData ANY DEFINED BY protocol,
  optionalData ANY DEFINED BY protocol OPTIONAL
}
~~~

Для начала мы объявляем структуру SecurityInfo, набор стандартных функций (аллокаторы new/free и кодеки i2d/d2i) и набор функций для печати:

~~~C
typedef struct security_info_st {
  ASN1_OBJECT*	protocol;
  ASN1_TYPE*	required;
  ASN1_TYPE*	optional;
} SecurityInfo;

DECLARE_ASN1_FUNCTIONS(SecurityInfo);
DECLARE_ASN1_PRINT_FUNCTION(SecurityInfo)

~~~

Теперь мы можем объявить структуру SecurityInfoList. Она представляет собой список структур SecurityInfo.

~~~C
typedef STACK_OF(SecurityInfo) SecurityInfoList;
~~~

Затем необходимо предоставить всю необходимую информацию об этой структуре кодеку ASN.1:

~~~C
DECLARE_STACK_OF(SecurityInfo)       // Объявляем стек из SecurityInfo
DECLARE_ASN1_SET_OF(SecurityInfo)    // Если мы сможем воспользоваться mkstack.pl

// Объявляем ASN.1 структуру SecurityInfoList
DECLARE_ASN1_ITEM(SecurityInfoList)  
DECLARE_ASN1_FUNCTIONS(SecurityInfoList); // стандартные функции (new, free, i2d, d2i)
DECLARE_ASN1_PRINT_FUNCTION(SecurityInfoList) // функции печати
~~~

