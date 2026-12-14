## NAME: VISHNU KM
## REGISTER NO: 212223240185
## EX. NO.3
## DATE: 14/12/2026

## Implementation of Approximate Inference in Bayesian Networks

## Aim: 
   To construct a python program to implement approximate inference using Gibbs Sampling.</br>
## Algorithm:
   Step 1: Bayesian Network Definition and CPDs:<br>
    <ul> <li>Define the Bayesian network structure using the BayesianNetwork class from pgmpy.models.</li>
    <li>Define Conditional Probability Distributions (CPDs) for each variable using the TabularCPD class.</li>
    <li>Add the CPDs to the network.</li></ul>
    Step 2: Printing Bayesian Network Structure:<br>
    <ul><li>Print the structure of the Bayesian network using the print(network) statement.</li></ul>
   Step 3: Graph Visualization:
    <ul><li>Import the necessary libraries (networkx and matplotlib).</li>
    <li>Create a directed graph using networkx.DiGraph().</li>
    <li>Define the nodes and edges of the graph.</li>
    <li>Add nodes and edges to the graph.</li>
    <li>Optionally, define positions for the nodes.</li>
    <li>Use nx.draw() to visualize the graph using matplotlib.</li></ul>
    Step 4: Gibbs Sampling and MCMC:<br>
    <ul><li>Initialize Gibbs Sampling for MCMC using the GibbsSampling class and provide the Bayesian network.</li>
    <li>Set the number of samples to be generated using num_samples.</li></ul>
    Step 5: Perform MCMC Sampling:<br>
    <ul><li>Use the sample() method of the GibbsSampling instance to perform MCMC sampling.</li>
    <li>Store the generated samples in the samples variable.</li></ul>
    Step 6: Approximate Probability Calculation:<br>
    <ul><li>Specify the variable for which you want to calculate the approximate probabilities (query_variable).</li>
    <li>Use .value_counts(normalize=True) on the samples of the query_variable to calculate approximate probabilities.</li></ul>
    Step 7:Print Approximate Probabilities:<br>
    <ul><li>Print the calculated approximate probabilities for the specified query_variable.</li></ul>



## Program:
print("Bayesian Network Structure:")
print(alarm_model.check_model())

# Draw the graph (fixed for new matplotlib)
G = nx.DiGraph()
nodes = ["Burglary", "Earthquake", "Alarm", "JohnCalls", "MaryCalls"]
edges = [
    ("Burglary", "Alarm"),
    ("Earthquake", "Alarm"),
    ("Alarm", "JohnCalls"),
    ("Alarm", "MaryCalls"),
]
G.add_nodes_from(nodes)
G.add_edges_from(edges)

pos = {
    "Burglary": (0, 0),
    "Earthquake": (2, 0),
    "Alarm": (1, -2),
    "JohnCalls": (0, -4),
    "MaryCalls": (2, -4),
}

fig, ax = plt.subplots()
nx.draw_networkx(
    G,
    pos=pos,
    ax=ax,
    with_labels=True,
    node_size=1500,
    node_color="skyblue",
    font_size=10,
    font_weight="bold",
    arrowsize=20
)
plt.title("Bayesian Network: Burglar Alarm Problem")
plt.axis("off")
plt.show()

# Gibbs Sampling
```

gibbssampler = GibbsSampling(alarm_model)
num_samples = 10000
samples = gibbssampler.sample(size=num_samples)

query_variable = "Burglary"
query_result = samples[query_variable].value_counts(normalize=True)
print(f"\nApproximate probabilities of {query_variable}:")
print(query_result)

```

## Output:

<img width="643" height="552" alt="image" src="https://github.com/user-attachments/assets/6a9c3866-0889-4233-9d52-45b679a4216b" />

<img width="375" height="107" alt="Screenshot 2026-10-28 092005" src="https://github.com/user-attachments/assets/181f926d-9755-4531-8aee-aa740d9e6b54" />


## Result:
Thus, Gibb's Sampling( Approximate Inference method) is succuessfully implemented using python.
