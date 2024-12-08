# Here we collect codecs different from the standard codecs in Open3Edatapoints.py
if in your Open3Edatapoints_6xy.py some RawCodec appears, look here for one matching DID and data length. 

## Vitocal 250-A
        2334 : O3EComplexType(3, "EvaporatorVaporTemperatureSensor",[O3EInt16(2, "Temperature", scale=0.1, signed=True), O3EByteVal(1, "Status")]),


## Vitodens 300-W
        274 : O3EComplexType(9, "OutsideTemperatureSensor", [O3EInt16(2, "Actual", signed=True), O3EInt16(2, "Average", signed=True), O3EInt16(2, "Minimum", signed=True), O3EInt16(2, "Maximum", signed=True), O3EByteVal(1, "Unknown")]),
        627 : O3EUtf8(12, "CentralHeatingOneCircuitName"),
        628 : O3EUtf8(12, "CentralHeatingTwoCircuitName"),
        629 : O3EUtf8(12, "CentralHeatingThreeCircuitName"),
        630 : O3EUtf8(12, "CentralHeatingFourCircuitName"),
        631 : O3EUtf8(12, "CentralHeatingFiveCircuitName"),
        632 : O3EUtf8(12, "CentralHeatingSixCircuitName"),
        633 : O3EUtf8(12, "CentralHeatingSevenCircuitName"),
        634 : O3EUtf8(12, "CentralHeatingEightCircuitName"),
