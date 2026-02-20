# This page provides an overview of the most important data points

[Vitocal](#data-points-of-vitocal-250)

[VX3](#data-points-of-vx3)

## Data points of Vitocal 250
<img width="1689" height="820" alt="VitoCal-252 Schema Kältekreis DIDs" src="https://github.com/user-attachments/assets/6cd47ddf-d733-41ed-8d6a-8dc1f0e3a2f3" />

|  Did | ID   | Codec | Length | Unit  |  Description |  Access | Further info |
| ---: | :--- | :---  | ---:   | :---: |  :--- | :---:  | :---         |
|**268**|[**FlowTemperatureSensor**](## "Flow temperature in the primary circuit downstream from the heat generator")|*O3EComplexType*|9||Flow temperature in the primary circuit downstream from the heat generator|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "Actual state of sensor {0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1||Actual state of sensor|||
|**269**|[**ReturnTemperatureSensor**](## "Flow temperature in the primary circuit upstream from the heat generator")|*O3EComplexType*|9||Flow temperature in the primary circuit upstream from the heat generator|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**271**|[**DomesticHotWaterSensor**](## "Actual temperature domestic hot water buffer")|*O3EComplexType*|9||Actual temperature domestic hot water buffer|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**320**|[**PrimaryHeatExchangerLiquidTemperatureSensor**](## "Actual temperature primary heat exchanger inlet")|*O3EComplexType*|9||Actual temperature primary heat exchanger inlet|ro||
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**321**|[**CompressorInletTemperatureSensor**](## "Actual temperature compressor inlet")|*O3EComplexType*|9||Actual temperature compressor inlet|ro||
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|hPa||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**322**|[**CompressorInletPressureSensor**](## "Actual pressure compressor inlet")|*O3EComplexType*|9||Actual pressure compressor inlet|ro||
| |- Actual|O3EInt16|2|hPa||||
| |- Minimum|O3EInt16|2|hPa||||
| |- Maximum|O3EInt16|2|hPa||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Unknown|O3EByteVal|1|||||
|**324**|[**CompressorOutletTemperatureSensor**](## "Actual temperature compressor outlet")|*O3EComplexType*|9||Actual temperature compressor outlet|ro||
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**325**|[**CompressorOutletPressureSensor**](## "Actual pressure compressor outlet")|*O3EComplexType*|9||Actual pressure compressor outlet|ro||
| |- Actual|O3EInt16|2|hPa||||
| |- Minimum|O3EInt16|2|hPa||||
| |- Maximum|O3EInt16|2|hPa||||
| |- Average|O3EInt16|2|hPa||||
| |- Unknown|O3EByteVal|1|||||
|**355**|[**SecondaryHeatExchangerLiquidTemperatureSensor**](## "Actual temperature secondary heat exchanger outlet")|*O3EComplexType*|9||Actual temperature secondary heat exchanger outlet|ro||
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Error|O3EByteVal|1|||||
|**381**|[**CentralHeatingPump**](## "Status of the primary circuit pump")|*O3EComplexType*|4||Status of the primary circuit pump|ro|[Link](https://github.com/open3e/open3e/discussions/212)|
| |- State|O3EByteVal|1|||||
| |- TargetValue|O3EInt8|1|||||
| |- Actual|O3EInt8|1|||||
| |- Unknown|RawCodec|1||||
|**389**|[**ElectronicExpansionValveOneCurrentPositionPercent**](## "Actual position expansion valve one (secondary heat exchanger outlet)")|O3EInt8|1|%|Actual position expansion valve one (secondary heat exchanger outlet)|ro||
|**391**|[**ElectronicExpansionValveTwoCurrentPositionPercent**](## "Actual position expansion valve two (evaporator outlet)")|O3EInt8|1|%|Actual position expansion valve two (evaporator outlet)|ro||
|**391**|[**ElectronicExpansionValveTwoCurrentPositionPercent**](## "Actual position expansion valve two (evaporator outlet)")|O3EInt8|1|%|Actual position expansion valve two (evaporator outlet)|ro||
|**1043**|[**AllengraSensor**](## "Flow rate and temperature in the primary circuit of the heat generator")|*O3EComplexType*|5||Flow rate and temperature in the primary circuit of the heat generator|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|l/h||||
| |- Temperature|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Unknown|RawCodec|1||||
|**1769**|[**PrimaryInletTemperatureSensor**](## "Temperature at Primary Inlet of Heat Pump")|*O3EComplexType*|9||Temperature at Primary Inlet of Heat Pump|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**1772**|[**CompressorOilTemperatureSensor**](## "Actual Compressor Oil Temperature")|*O3EComplexType*|9||Actual Compressor Oil Temperature|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**1775**|[**PrimaryCircuitFanOne**](## "Speed of Fan 1")|O3EByteVal|1|%|Speed of Fan 1|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest)|
|**1776**|[**PrimaryCircuitFanTwo**](## "Speed of Fan 2")|O3EByteVal|1|%|Speed of Fan 2|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest)|
|**2333**|[**EconomizerLiquidTemperatureSensor**](## "Actual temperature economizer inlet")|*O3EComplexType*|9||Actual temperature economizer inlet|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**2334**|[**EvaporatorVaporTemperatureSensor**](## "Actual temperature avaporator inlet")|*O3EComplexType*|9||Actual temperature avaporator inlet|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||
|**2346**|[**CompressorSpeedPercent**](## "Actual speed of heat pump compressor")|O3EInt8|1|%|Actual speed of heat pump compressor|ro|[Link](https://github.com/open3e/open3e/wiki/036-DoI-%E2%80%90-Data-points-of-Interest#data-points-relevant-for-heat-pump-curcuit-of-vitocal-250)|
|**2488**|[**CurrentElectricalPowerConsumptionSystem**](## "Actual total electrical power consumption of the system")|O3EInt32|4|W|Actual total electrical power consumption of the system|ro||
|**2496**|[**CurrentThermalCapacitySystem**](## "Actual thermal power output of the system")|O3EInt32|4|W|Actual thermal power output of the system|ro||
|**3016**|[**HeatingBufferTemperatureSensor**](## "Actual temperature of the heating buffer")|*O3EComplexType*|9||Actual temperature of the heating buffer|ro||
| |- Actual|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Minimum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Maximum|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- Average|O3EInt16|2|[°C](## "°C or °F (system configuration)")||||
| |- [SensorStatus](## "{0: no_error, 1: interruption, 2: short_circuit, 3: electrical_fault, 4: not_available, 5: invalidates}")|O3EEnum|1|||||

## Data points of VX3
<img width="1147" height="797" alt="vx3_schema_energiefluss_dids" src="https://github.com/user-attachments/assets/f4ccc944-c105-4afb-9d9a-8865e08f248e" />
