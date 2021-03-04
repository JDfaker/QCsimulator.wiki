First, create a quantum circuit instance, here the example creates a circuit with 3 qubits 

`qc = QuantumCircuit(3)`

You can check your current qubits state of your circuit with

`qc.show_state()`

Then, apply any gate you want, here the example uses Hardmard gate and apply it on the wire with 0 index which is the first qubit

`qc.apply_hardmard(0)`

You can check your current qubits state of your circuit after applying a gate with

`qc.show_state()`

You can also use plot_pr() to show the probabilities of each qubit state

`qc.plot_pr()`

## Example of Grover search with 5 qubits

Initialize a quantum circuit called my_qc

`my_qc = QC(5)`

Make the qubits state to superposition

`my_qc.apply_hardmard(0)`

`my_qc.apply_hardmard(1)`

`my_qc.apply_hardmard(2)`

`my_qc.apply_hardmard(3)`

`my_qc.apply_hardmard(4)`

Apply oracle and amplification unitary operator, here I mark the state '2'

`my_qc.apply_grover_oracle(2)`

`my_qc.apply_amplification()`

You can plot the probabilities of each state after two reflection
 
`qc.plot_pr()`

You can keep doing these two unitary operators to see when this circuit maximizes the probability of state '2'

`my_qc.apply_grover_oracle(2)`

`my_qc.apply_amplification()`

`my_qc.apply_grover_oracle(2)`

`my_qc.apply_amplification()`

`my_qc.apply_grover_oracle(2)`

`my_qc.apply_amplification()`

`my_qc.plot_pr()`