## Embla

Embla RemLogic 1.2 uses XML file format for annotation files and consists of the following sections.


### Event Types

```
<EventTypes>
		<EventType dt:dt="string">APNEA</EventType>
		<EventType dt:dt="string">APNEA-CENTRAL</EventType>
		<EventType dt:dt="string">APNEA-MIXED</EventType>
		<EventType dt:dt="string">APNEA-OBSTRUCTIVE</EventType>
		<EventType dt:dt="string">DESAT</EventType>
		<EventType dt:dt="string">HYPOPNEA</EventType>
		<EventType dt:dt="string">LIGHTS-OFF</EventType>
		<EventType dt:dt="string">LIGHTS-ON</EventType>
</EventTypes>
```

### Events

**Desaturation Event**

```
		<Event>
			<Type dt:dt="string">DESAT</Type>
			<Location dt:dt="string">SpO2.Averaged-Probe</Location>
			<StartTime dt:dt="string">2010-01-20T23:01:30.711129</StartTime>
			<StopTime dt:dt="string">2010-01-20T23:02:14.711129</StopTime>
			<Parameters>
				<Parameter>
					<Key dt:dt="string">Sub Classification History</Key>
					<Value>
						<Parameters>
							<Parameter>
								<Key dt:dt="string">1</Key>
								<Value>
									<Parameters>
										<Parameter>
											<Key dt:dt="string">is manual</Key>
											<Value dt:dt="boolean">0</Value>
										</Parameter>
										<Parameter>
											<Key dt:dt="string">supertype</Key>
											<Value dt:dt="string">DESAT</Value>
										</Parameter>
										<Parameter>
											<Key dt:dt="string">type</Key>
											<Value dt:dt="string">DESAT</Value>
										</Parameter>
									</Parameters>
								</Value>
							</Parameter>
						</Parameters>
					</Value>
				</Parameter>
				<Parameter>
					<Key dt:dt="string">UserVariables</Key>
					<Value>
						<Parameters>
							<Parameter>
								<Key dt:dt="string">Begin of desat</Key>
								<Value dt:dt="r8">95</Value>
							</Parameter>
							<Parameter>
								<Key dt:dt="string">End of desat</Key>
								<Value dt:dt="r8">91</Value>
							</Parameter>
							<Parameter>
								<Key dt:dt="string">SpO2 drop</Key>
								<Value dt:dt="r8">4</Value>
							</Parameter>
						</Parameters>
					</Value>
				</Parameter>
			</Parameters>
		</Event>
```

**Respiratory/Apnea/Hypopnea**

```
<Event>
	<Type dt:dt="string">HYPOPNEA</Type>
	<Location dt:dt="string">Resp.Sum-Inductive</Location>
	<StartTime dt:dt="string">2010-01-21T02:12:25.695708</StartTime>
	<StopTime dt:dt="string">2010-01-21T02:12:36.772637</StopTime>
	<Parameters>
		<Parameter>
		  <Key dt:dt="string">Sub Classification History</Key>
			<Value>
				<Parameters>
					<Parameter>
						<Key dt:dt="string">1</Key>
						<Value>
							<Parameters>
								<Parameter>
									<Key dt:dt="string">is manual</Key>
									<Value dt:dt="boolean">1</Value>
								</Parameter>
								<Parameter>
									<Key dt:dt="string">supertype</Key>
									<Value dt:dt="string">HYPOPNEA</Value>
								</Parameter>
								<Parameter>
									<Key dt:dt="string">type</Key>
									<Value dt:dt="string">HYPOPNEA</Value>
								</Parameter>
							</Parameters>
						</Value>
					</Parameter>
				</Parameters>
			</Value>
		</Parameter>
	</Parameters>
</Event>
```