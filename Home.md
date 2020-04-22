## Framework Under Construction
### Current Aims
* Create a separation from atomic objects and composite objects.

Atomic objects should not have additional attributes other than the data; nor inherent and such of equal problem to prevent possibly language depended hidden attributes as references or house holding for maintenance purposes that effect minimal structure size of such an object.

Also to dependency of its form constructors are not defined and kept default.

Alignment can be managed regardless as this will effect large list, but the unused memory as a result of alignment should be considered unimportant or disposable or machine/language depended information is implied to be stored, additional memory references e.g. parent class or such result into miss when passing to the GPU or across the network.

It is possible to add functions to atomic classes to compute or sore retractable attributes just ensure these need no class based attributes. just as long as it does not effect the `sizeof()` operation on the structure.
```c++
template<FSize SizeData, typename TypeValue>
struct TAtomic
{
	TypeValue _Data[SizeData];

	FSize Size()
	{
		return SizeData;
	}
}
```
Atomic objects are used in collection like structures e.g. lists or tables where its important that memory is data specific only an has no alternate information stored since these are again only important to the context of the language and machine.
* A dynamic implementation of each static/stack object.

The way this is implemented still needs more thinking towards the use of it, the static or template example. In a way `FDescriptor` already holds a raw version.
```c++
template<FSize SizeData, typename TypeValue>
struct TExample
{
	TypeValue _Data[SizeData];
}

/* TODO TypeValue only template and dynamic size */

struct FExample
{
	FSize _Size, _ValueSize;
	FPointer _Data;

	FExample()
	{
		_Size = _ValueSize = 0;
		_Data = NullPtr;
	}

	FExample(FSize ValueSize) : FExample(NullPtr, ValueSize) {}
	
	FExample(FSize DataSize, FSize ValueSize) : FExample()
	{
		Reserve(ValueSize * DataSize, True, True);
	}

	~FExample()
	{
		FBoolean bFree = _Data;
		if (bFree) { Remove(_Data); }
		_Data = NullPtr;
	}

	/* ... */
}
```
Maybe pure dynamic objects will be made private `_FExample`
* Find a way to associate these two elements with each other if possible.

This without influencing the object objects need be cast able into each other, can be done overloading the cast operators, assignment operators, and equality operators. Allowing
```c++
/* declare objects */
TExample<2, FReal> StaticExample();
TExample<FReal> DynamicTypedExample(2), DynamicTypedEmpty();
FExample DynamicPureExample(2, sizeof(FReal)), DynamicEmpty();

/* initialize them with value */
StaticExample = 0.0;
DynamicExample = 0.0;
DynamicTypedExample = 0.0;
DynamicPureExample = 0.0;

/* holds False */
StaticExample == DynamicEmpty;
/* holds True */
DynamicTypeExample == StaticExample;
/* copy into StaticExample */
StaticExample = DynamicPureExample;
/* copy into DynamicTypedExample */
DynamicTypedExample = DynamicTypedExample;
/* copy into DynamicEmpty */
DynamicEmpty = StaticExample
/* holds True */
DynamicEmpty == StaticExample
/* ... */
```
* Each object data related should be deducible to a descriptor (a non template atomic object) form only.

`FDescriptor` object contains minimum data to exchange data in-depended of the structure implementation. 
```c++
struct FDescriptor
{
	FSize Type, SizeOf, Size, _Size, Stride, Offset, N;
	FBoolean bHeap;
	union
	{
		FPointer Pointer;
		FRaw *Raw;
		FByte *Bytes;
	};
}
```
The constructor should be included/associated to the object or obtained somehow, in this c++ framework a constant descriptor function is included. Note type flag standards still need be introduced.
```c++
template<FSize SizeData, typename TypeValue>
struct TExample
{
	TypeValue _Data[SizeData];

	const FDescriptor Descriptor() const
	{
		FDescriptor _Descriptor;

		_Descriptor.Type = None;
		_Descriptor.SizeOf = sizeof(TypeValue);
		_Descriptor.Size = SizeData;
		_Descriptor._Size = SizeData;
		_Descriptor.N = 0;
		_Descriptor.bHeap = False;
		_Descriptor.Bytes = (FByte *) &_Data[0];
		_Descriptor.Offset = 0;
		_Descriptor.Stride = 0;
		return _Descriptor;
	}
}
```