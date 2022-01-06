An Enhancements is a named funciton that works on a RSS feed to make them more useful.

The transformation logic can be thought of as:

    Enhance(Params) -> (RSS) -> RSS

So Enhance1(RSS) can actually be implemented as:

    Enhance1 = (RSS) => EnhanceA(EnhanceB(RSS))

or

    Enhance1 = (ParamsA, ParamsB) => compose(EnhanceA(ParamsA),EnhanceB(ParamsB))

