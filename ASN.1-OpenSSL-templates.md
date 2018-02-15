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

В исходном файле мы должны предоставить информацию для кодека ASN.1 и реализовать объявленные ф-ции:

~~~C
// Любая C-структура кодируется в ASN.1 как последовательность:
ASN1_SEQUENCE(SecurityInfo) = {
        ASN1_SIMPLE(SecurityInfo, protocol, ASN1_OBJECT),
        ASN1_SIMPLE(SecurityInfo, required, ASN1_TYPE),
        ASN1_SIMPLE(SecurityInfo, optional, ASN1_TYPE),
}ASN1_SEQUENCE_END(SecurityInfo);

IMPLEMENT_ASN1_ALLOC_FUNCTIONS(SecurityInfo)
IMPLEMENT_ASN1_PRINT_FUNCTION(SecurityInfo)

// SecurityInfoList это SET OF, поэтому мы прибегнем к особой магии:
ASN1_ITEM_TEMPLATE(SecurityInfoList) =
        ASN1_EX_TEMPLATE_TYPE(ASN1_TFLG_SET_OF, V_ASN1_SET, SecurityInfos /* Display name */, SecurityInfo)
ASN1_ITEM_TEMPLATE_END(SecurityInfoList);

IMPLEMENT_ASN1_FUNCTIONS(SecurityInfoList)
IMPLEMENT_ASN1_PRINT_FUNCTION(SecurityInfoList)
~~~

Вот так авторы OpenSSL форсируют использование тега SET вместо SEQUENCE:

~~~C
*
 * When verifying attributes we need to use the received order. So we use
 * SEQUENCE OF and tag it to SET OF
 */

ASN1_ITEM_TEMPLATE(PKCS7_ATTR_VERIFY) =
        ASN1_EX_TEMPLATE_TYPE(ASN1_TFLG_SEQUENCE_OF | ASN1_TFLG_IMPTAG | ASN1_TFLG_UNIVERSAL,
                                V_ASN1_SET, PKCS7_ATTRIBUTES, X509_ATTRIBUTE)
ASN1_ITEM_TEMPLATE_END(PKCS7_ATTR_VERIFY)
~~~

Но это ещё не всё.
