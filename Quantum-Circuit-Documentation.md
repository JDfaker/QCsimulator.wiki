# Class:
QuantumCircuit
***

## Variables:
### state
current qubits state
### qn
the number of qubits
***

## Methods:
### show_state()
print the current qubits state
### get_initial_state()
initialize the qubits state according to the number of qubits
### tensor_product(V,W)
tensor product of two matrix

Input:
* V: a two-dimensional NumPy matrix
* W: a two-dimensional Numpy matrix

Output:
a two-dimensional Numpy matrix
### apply_hardmard(wire_index)
apply Hardmard gate on current qubits state.

Input:
* wire_index: int
### apply_pauliX(wire_index)
apply PauliX gate on current qubits state.

Input:
* wire_index: int
### apply_pauliY(wire_index)
apply PauliY gate on current qubits state.

Input:
* wire_index: int
### apply_pauliZ(wire_index)
apply PauliZ gate on current qubits state.

Input:
* wire_index: int
### apply_swap(wire_index1,wire_index2)
apply swap gate on current qubits state.

Input:
* wire_index1: int
* wire_index2: int

<|wire_index2-wire_index1|=1>
### apply_controlZ(control_qubit,target_qubit)
apply control Z gate on current qubits state.

Input:
* control_qubit: int or list
* target_qubit: int
### apply_cnot(control_qubit,target_qubit)
apply control not gate on current qubits state.

Input:
* control_qubit: int or list
* target_qubit: int
### apply_grover_oracle(marks)
apply grover oracle unitary operator on current qubits state.

Input:
* marks: int or list
### apply_amplification()
apply grover amplification unitary operator on current qubits state.
### plot_pr()
plot the probabilities of getting each qubit state.