Допустим мы имеем ASN.1 описание структуры SecurityInfos, которая представляет собой набор структур SecurityInfo:

~~~
SecurityInfos ::= SET OF SecurityInfo
SecurityInfo ::= SEQUENCE {
  protocol OBJECT IDENTIFIER,
  requiredData ANY DEFINED BY protocol,
  optionalData ANY DEFINED BY protocol OPTIONAL
}
~~~

Для начала мы объявляем структуру SecurityInfo:

~~~
typedef struct security_info_st {
  ASN1_OBJECT*	protocol;
  ASN1_TYPE*	required;
  ASN1_TYPE*	optional;
} SecurityInfo;
~~~