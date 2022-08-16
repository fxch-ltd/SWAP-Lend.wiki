Security List

The Security List message returns the list of securities traded on SWAP/Lend in response to the SecurityListRequest.

GET /api/marketstruct/security/seclistreq

Response:

[
    {
        "ClearingBusinessDate":"0.00999800",
        "SecurityListID"
SecurityListDesc
SecurityListType
SecurityRequestResult
TransactTime
TotNoRelatedSym
MarketID
MarketSegmentID
LastFragment
SecListGrp
NoRelatedSym
Instrument


Symbol


Product
ProductComplex
SecurityGroup
SecurityType




SecuritySubType
MaturityDate




MaturityTime
MinPriceIncrement
SettlMethod
PriceQuoteMethod
SecurityDesc
DatedDate
InterestAccrualDate
InstrumentParties
NoInstrumentParties
InstrumentPartyID
InstrumentPartyRole
InstrumentPtysSubGrp
NoInstrumentPartySubIDs
InstrumentPartySubID
InstrumentPartySubIDType




SecurityTradingRules
BaseTradingRules
PriceType

Currency
InstrmtLegSecListGrp
NoLegs
InstrumentLeg


LegSymbol
LegProduct
LegSecurityType
LegMaturityDate
LegMaturityTime
LegSecurityDesc
LegRatioQty
LegSide
LegCurrency

LegSettlType
        "coin":"PAXG"
    }
]