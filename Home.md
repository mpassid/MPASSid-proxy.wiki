# Welcome to the MPASSid-proxy wiki!

This wiki contains documentation for MPASSid proxy. The documentation contains also descriptions about our automation processes,  which might occasionally be Finland specific and needs to be modified when MPASSid proxy is used elsewhere. 

If you are implementing a service which would use MPASSid as an authentication method, you are implementing a SAML service provider. 

# Technical documentation

## Architecture

## SAML Profile

The SAML profile is based on [SAML2int profile v0.2.1](http://saml2int.org/profile) with the following constraints:

* All the production service endpoints must use https-scheme
* Only _urn:oasis:names:tc:SAML:2.0:nameid-format:transient_ name identifier format is supported

### Request message

SP must send the SAML authentication request message using the _urn:oasis:names:tc:SAML:2.0:bindings:HTTP-Redirect_ binding. An example of such a message is as follows (one sent by the [test-application](https://github.com/Digipalvelutehdas/MPASSid-proxy/tree/master/test-application):

<pre>GET https://mpass-proxy-test.csc.fi/idp/profile/SAML2/Redirect/SSO?SAMLRequest=fZJfb8IgFMW%2FSsN7S2nrnxHbxOnDTNw0ttvDXhaKOEkodFy66bcfWrfoiwlPcO459%2FzCBFijWjrt3F5vxFcnwAWHRmmg54ccdVZTw0AC1awRQB2n5fR5SZMopq01znCjUDAFENZJo2dGQ9cIWwr7Lbl43SxztHeupRiThyQiw3EUR2QQ43Iv69oo4fYRgMEnzwSvV2WFgrlfQmp2suuHwU83LQMIfeLhGDoviDjwaCex3LbY3%2B6kEheTjdhKK7jDZblCwWKeo4%2BHbLgd7diIjHmW1mld72JSJ%2F7wLKuzwcDLADqx0OCYdjlKYjIMSRImaRWPaZzSLH1HwfpS91HqrdSf99nUvQjoU1Wtw77Ym7BwLuUFqJicCNNzsL1ift%2BW%2FYFGxS0Z1raRMpwpDP9kJ%2Fgqos9r6Yv3XMzXRkl%2BDKZKmZ%2BZFcyJHBGEi37k9kMUvw%3D%3D&RelayState=ss%3Amem%3Abac1532652ab535b61b858e9e3ce81d38e2f3d00aa40f0465301711b7a461a7f HTTP/1.1
</pre>

The decoded SAMLRequest -parameter looks as following:

<pre>
&lt;samlp:AuthnRequest xmlns:samlp="urn:oasis:names:tc:SAML:2.0:protocol"
                    AssertionConsumerServiceURL="http://192.168.0.150/Shibboleth.sso/SAML2/POST"
                    Destination="https://mpass-proxy-test.csc.fi/idp/profile/SAML2/Redirect/SSO"
                    ID="_946d7fa718c43b3bbf01b21b2c44b455"
                    IssueInstant="2016-12-23T08:03:43Z"
                    ProtocolBinding="urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST"
                    Version="2.0"
                    &gt;
    &lt;saml:Issuer xmlns:saml="urn:oasis:names:tc:SAML:2.0:assertion"&gt;https://mpass-app.local/shibboleth&lt;/saml:Issuer&gt;
    &lt;samlp:NameIDPolicy AllowCreate="1" /&gt;
&lt;/samlp:AuthnRequest&gt;
</pre>

### Response message

The response message is sent via _urn:oasis:names:tc:SAML:2.0:bindings:HTTP-POST_ binding. The response contains one signed SAML assertion, containing the attributes defined in the next section.

## Data models

### Data model 1.0

The MPASS proxy issues the following SAML attributes about authenticated users:

* _urn:oid:2.5.4.4_ (single value): The last/family name of the user.
* _urn:oid:2.5.4.42_ (single value): The first/given name of the user.
* _ht<span>tp</span>://eidas.europa.eu/attributes/naturalperson/CurrentGivenName_ (single value): All the first/given names of the user.
* _urn:mpass.id:uid_ (single value): The unique identifier of the authenticated user. Currently recommended identifier for identifying the user. NOTE: will change if the user moves to another user registry.
* _urn:mpass.id:legacyCryptId_ (single value): The legacy (national) cryptID of the user divided to two parts with @ -character. The left-side contains the cryptID of the user as right-side contains an identifier to the source registry. For instance: f0ba7691aeff3ef2302d6edce5303641<span>@</span>ldap_test. This attribute is issued for legacy reasons, avoid using it if possible.
* _urn:mpass.id:legacyCryptIde_ (single value): A strengthened version of the legacy cryptID (see above) of the user, divided to two parts with @ -character. The left-side contains the strengthened (encrypted by MPASS proxy) version of the cryptID of the user as right-side contains an identifier to the source registry. For instance: 9ecb8b0256d0c177320037322cf87e4f1211f2df45a2f8e4a667ca5b24a10e89@ldap_test.
* _urn:mpass.id:municipalityCode_ (multi value): The municipality code of the authenticated user. See http://tilastokeskus.fi/meta/luokitukset/kunta/001-2017/index.html for mappings in Finland.
* _urn:mpass.id:municipality_ (multi value): The human-readable name of the municipality of the authenticated user.
* _urn:mpass.id:schoolCode_ (multi value): The school code of the authenticated user. See https://virkailija.opintopolku.fi/koodisto-service/ for the mappings in Finland. For example, https://virkailija.opintopolku.fi/koodisto-service/rest/codeelement/oppilaitosnumero_<schoolCode>
* _urn:mpass.id:school_ (multi value): The human-readable name of the school of the authenticated user.
* _urn:mpass.id:class_ (multi value): The class/group-information of the authenticated user. For instance: 8A or 3B.
* _urn:mpass.id:classLevel_ (multi value): The class/level-information of the authenticated user. For instance 8 or 3.
* _urn:mpass.id:role_ (multi value): The role of the user in four parts, divided with a _semicolon_ (;) character. First municipality, followed by school code, group and role in the group. For instance _Helsinki;32132;9A;Oppilas_.

All the attributes are issued in the SAML NameFormat _urn:oasis:names:tc:SAML:2.0:attrname-format:uri_.
