# NeonFormat Attribute

The `NeonFormat` attribute allows TBytes properties or fields to be serialized in TBase64 format. In order to achieve that you must register a (new) custom serializer: `TBytesSerializer`.
This feature is useful to output large chunck of data stored as 

By default TBytes are serialized by an array of bytes:

``` delphi
var b: TBytes;
b := [5,12,6,55,30];

// JSON ==> "[5,12,6,55,30]"
```

If you register the `TBytesSerializer`

``` delphi
var
  LConf: INeonConfiguration;
begin
  LConf := TNeonConfiguration.Default
    .RegisterItemFactory(TPetFactory);

```
the *default* output for the TBytes properties (or fields) becomes Base64

``` delphi
var b: TBytes;
b := [5,12,6,55,30];

// JSON ==> "BQwGNx4="
```
In order to (selectively) switch to the native format even with the `TBytesSerializer` you must annotate the property (or field) with the `NeonFormat` attribute

``` delphi

[NeonFormat(NeonFormat.Native)]
property Stuff: TBytes read FStuff write FStuff;

Obj.Stuff := [5,12,6,55,30];

// JSON ==> "[5,12,6,55,30]"
```
