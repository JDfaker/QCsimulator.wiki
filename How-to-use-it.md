First, create a quantum circuit instance, here the example creates a circuit with 3 qubits 

`qc = QuantumCircuit(3)`

You can check your current qubits state of your circuit with

`print(qc.state)`

Then, apply any gate you want, here the example uses hardmard gate and apply it on the wire with 0 index which is the first qubit

`qc.apply_hardmard(0)`

You can check your current qubits state of your circuit after apply a gate with

`print(qc.state)`