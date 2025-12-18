# 10-Day Python for Quantum Mechanics
## Complete Beginner to Quantum Computing Ready - Theory + Practice

---

## **DAY 1: Python Basics & Setup**

### **Theory: What is Python?**

Python is a programming language that lets you communicate with computers. Think of it like learning a new language to talk to a very literal friend who follows instructions exactly.

**Why Python for Quantum Mechanics?**
- It's easy to learn (reads almost like English)
- Has powerful libraries for math and physics
- Scientists worldwide use it for research
- Free and works on all computers

### **Installation Step-by-Step**

**Method 1: Anaconda (RECOMMENDED for beginners)**

1. **Download Anaconda:**
   - Go to: https://www.anaconda.com/download
   - Click the big download button for your operating system (Windows/Mac/Linux)
   - Wait for download (it's about 500MB)

2. **Install Anaconda:**
   - **Windows:** Double-click the downloaded file → Click "Next" → Accept terms → Install for "Just Me" → Choose default location → Finish
   - **Mac:** Open the .pkg file → Follow instructions → Enter password when asked
   - **Linux:** Open terminal → Type `bash Anaconda3-*.sh` → Press Enter when asked → Type "yes" to accept

3. **Verify Installation:**
   - **Windows:** Open "Anaconda Navigator" from Start Menu
   - **Mac/Linux:** Open Terminal → Type `conda --version`
   - If you see a version number, success!

4. **Launch Jupyter Notebook:**
   - Open Anaconda Navigator
   - Click "Launch" under Jupyter Notebook
   - A web page opens (this is your coding environment!)

**Method 2: Standard Python (Alternative)**

1. Go to python.org → Downloads → Download latest version (3.10+)
2. Install (check "Add Python to PATH" on Windows!)
3. Open terminal/command prompt
4. Install libraries: `pip install numpy pandas matplotlib scipy jupyter`

### **Theory: Understanding Programming Concepts**

**What is a Variable?**
A variable is like a labeled box that stores information. You give it a name and put data inside.

**Analogy:** Like labeling a jar "Sugar" and putting sugar in it. When you need sugar, you check the jar labeled "Sugar."

```python
# This is a comment - Python ignores it (for humans to read)

# Creating variables - storing information
mass = 9.109e-31  # Electron mass in kilograms
charge = -1.602e-19  # Electron charge in Coulombs

# Python now "remembers" these values
```

**What does `9.109e-31` mean?**
- This is scientific notation: 9.109 × 10^(-31)
- Same as: 0.0000000000000000000000000000009109
- Much easier to write and read!

### **Theory: Data Types - Different Kinds of Information**

Computers need to know what TYPE of information you're storing.

**1. Numbers (Integers)**
Whole numbers: 1, 2, 100, -5
```python
quantum_number_n = 3  # Principal quantum number
electrons = 2  # Number of electrons
```

**2. Numbers (Floats)**
Decimal numbers: 3.14, -0.5, 2.71828
```python
wavelength = 500.5  # nanometers
energy = 13.6  # electron volts
```

**3. Strings (Text)**
Any text in quotes
```python
particle = "electron"
state = "excited"
equation = "E = mc²"
```

**4. Booleans (True/False)**
Only two values: True or False
```python
is_entangled = True
is_measured = False
```

**5. Complex Numbers (Special for Quantum!)**
Numbers with real and imaginary parts: 3 + 4i
```python
wave_function = 3 + 4j  # Python uses 'j' instead of 'i'
```

**Why complex numbers in quantum mechanics?**
Quantum wave functions are inherently complex! The imaginary part is as real (physically) as the real part.

### **Theory: Mathematical Operations**

**Basic Arithmetic:**
```python
# Addition
total = 10 + 5  # Result: 15

# Subtraction
difference = 10 - 5  # Result: 5

# Multiplication
product = 10 * 5  # Result: 50

# Division
quotient = 10 / 5  # Result: 2.0 (always gives float)

# Integer Division (no decimals)
int_quotient = 10 // 3  # Result: 3

# Remainder (modulo)
remainder = 10 % 3  # Result: 1

# Exponentiation (power)
squared = 5 ** 2  # Result: 25 (5²)
cubed = 2 ** 3  # Result: 8 (2³)
```

### **Practical Example: Calculate Photon Energy**

**Theory:** Energy of a photon is E = hf = hc/λ
- h = Planck's constant = 6.626 × 10^(-34) J·s
- c = Speed of light = 3 × 10^8 m/s
- λ = wavelength

```python
# Given: Red light with wavelength 650 nm
h = 6.626e-34  # Planck constant (Joule-seconds)
c = 3e8  # Speed of light (meters/second)
wavelength = 650e-9  # Convert nanometers to meters (650 nm = 650 × 10^-9 m)

# Calculate frequency: f = c / λ
frequency = c / wavelength

# Calculate energy: E = h × f
energy_joules = h * frequency

# Convert to electron volts (more useful unit)
# 1 eV = 1.602 × 10^-19 J
energy_ev = energy_joules / 1.602e-19

print(f"Photon energy: {energy_ev:.2f} eV")
# Output: Photon energy: 1.91 eV
```

**What is `print()`?**
A function that displays output on screen. The `f` before the string makes it a "formatted string" where you can insert variables using `{variable}`.

**What is `:.2f`?**
Format code meaning "show 2 decimal places"

### **Theory: Variables Can Change**

```python
# Variables are called "variables" because they can vary (change)!
energy = 10  # Start with 10
print(energy)  # Shows: 10

energy = energy + 5  # Add 5 to current value
print(energy)  # Shows: 15

# Shortcut notation
energy += 5  # Same as: energy = energy + 5
print(energy)  # Shows: 20
```

### **Practice Exercise with Explanation**

**Problem:** Calculate the de Broglie wavelength of an electron

**Theory Background:**
Louis de Broglie proposed that particles have wave properties. The wavelength is:
λ = h / p = h / (mv)

Where:
- λ = wavelength
- h = Planck's constant
- p = momentum
- m = mass
- v = velocity

```python
# Constants
h = 6.626e-34  # Planck constant (J·s)
m = 9.109e-31  # Electron mass (kg)
v = 1e6  # Electron velocity (m/s) - typical in electron microscope

# Calculate momentum
momentum = m * v

# Calculate wavelength
wavelength = h / momentum

# Convert to nanometers (more readable)
wavelength_nm = wavelength * 1e9

print(f"Electron momentum: {momentum:.3e} kg·m/s")
print(f"de Broglie wavelength: {wavelength:.3e} meters")
print(f"de Broglie wavelength: {wavelength_nm:.3f} nanometers")

# Expected output:
# Electron momentum: 9.109e-25 kg·m/s
# de Broglie wavelength: 7.273e-10 meters
# de Broglie wavelength: 0.727 nanometers
```

**What did we learn?**
1. How to store values in variables
2. How to do calculations
3. How to display results
4. How to convert between units

---

## **DAY 2: Control Flow & Functions**

### **Theory: Making Decisions (If Statements)**

Programs need to make decisions based on conditions. This is like saying "IF it's raining, THEN take an umbrella."

**Syntax Explanation:**
```python
if condition:
    # Do this if condition is True
    # Note: This line is INDENTED (4 spaces or 1 tab)
```

**Why indentation matters:**
Python uses indentation (spaces at the beginning of lines) to group code together. Other languages use brackets {}, but Python uses indentation. This makes code cleaner and more readable.

```python
# Example: Classify energy state of hydrogen atom
energy = -3.4  # electron volts

if energy < -13.6:
    print("This is impossible - too low!")
elif energy == -13.6:
    print("Ground state (n=1)")
elif energy > -13.6 and energy < 0:
    print("Excited state (bound)")
else:
    print("Ionized - electron is free!")
```

**Comparison Operators:**
- `==` means "is equal to" (note: TWO equal signs!)
- `!=` means "is not equal to"
- `<` means "less than"
- `>` means "greater than"
- `<=` means "less than or equal to"
- `>=` means "greater than or equal to"

**Logical Operators:**
- `and` - both conditions must be True
- `or` - at least one condition must be True
- `not` - reverses True/False

```python
# Example with multiple conditions
temperature = 300  # Kelvin
pressure = 1  # atmosphere

if temperature > 273 and pressure == 1:
    print("Water is liquid")
elif temperature <= 273 and pressure == 1:
    print("Water is solid (ice)")
```

### **Theory: Loops - Repeating Actions**

Computers are great at doing the same thing many times. That's what loops do!

**FOR Loop: "Do this for each item in a list"**

```python
# Calculate energy levels for n = 1, 2, 3, 4, 5
for n in range(1, 6):
    energy = -13.6 / (n ** 2)
    print(f"Level n={n}: Energy = {energy:.2f} eV")
```

**Understanding `range()`:**
- `range(1, 6)` creates numbers: 1, 2, 3, 4, 5 (stops BEFORE 6)
- `range(5)` creates numbers: 0, 1, 2, 3, 4 (default starts at 0)
- `range(0, 10, 2)` creates: 0, 2, 4, 6, 8 (step of 2)

**Output explanation:**
```
Level n=1: Energy = -13.60 eV  ← Ground state (lowest energy)
Level n=2: Energy = -3.40 eV
Level n=3: Energy = -1.51 eV
Level n=4: Energy = -0.85 eV
Level n=5: Energy = -0.54 eV   ← Higher energy (approaching 0)
```

**WHILE Loop: "Keep doing this while condition is True"**

```python
# Find first energy level above -1 eV
n = 1
while True:
    energy = -13.6 / (n ** 2)
    print(f"n={n}: E={energy:.2f} eV")
    
    if energy > -1:
        print(f"Found! First level above -1 eV is n={n}")
        break  # Exit the loop
    
    n += 1  # Increment n
```

**Understanding BREAK:**
`break` immediately exits the loop, even if the condition is still True.

### **Theory: Functions - Reusable Code Blocks**

**What is a function?**
A function is like a recipe. You give it ingredients (inputs), it follows steps, and gives you a result (output).

**Why use functions?**
1. **Avoid repetition:** Write once, use many times
2. **Organization:** Break complex problems into smaller pieces
3. **Reusability:** Use the same code in different programs
4. **Clarity:** Give meaningful names to operations

**Function Syntax:**
```python
def function_name(parameter1, parameter2):
    """
    This is a docstring - explains what the function does
    """
    # Do calculations
    result = parameter1 + parameter2
    return result  # Send back the answer
```

**Real Example: Energy Level Calculator**

```python
def calculate_energy_level(n, Z=1):
    """
    Calculate energy level for hydrogen-like atoms
    
    Parameters:
    n (int): Principal quantum number (1, 2, 3, ...)
    Z (int): Atomic number (1 for hydrogen, 2 for helium, etc.)
    
    Returns:
    float: Energy in electron volts (eV)
    
    Theory: E_n = -13.6 × Z² / n²
    This is the Rydberg formula for hydrogen-like atoms
    """
    rydberg_constant = 13.6  # eV
    energy = -rydberg_constant * (Z ** 2) / (n ** 2)
    return energy

# Using the function
hydrogen_ground = calculate_energy_level(1)  # n=1, Z=1 (default)
hydrogen_excited = calculate_energy_level(2)  # n=2, Z=1
helium_ground = calculate_energy_level(1, Z=2)  # n=1, Z=2

print(f"Hydrogen ground state: {hydrogen_ground} eV")
print(f"Hydrogen first excited: {hydrogen_excited} eV")
print(f"Helium+ ground state: {helium_ground} eV")
```

**Understanding Default Parameters:**
`Z=1` means if you don't specify Z, it uses 1 automatically.

**Understanding Return:**
`return` sends a value back to whoever called the function. Without `return`, the function does its work but gives back nothing (actually gives `None`).

### **Theory: Scope - Where Variables Live**

```python
global_variable = 100  # Lives everywhere

def my_function():
    local_variable = 50  # Only lives inside this function
    print(global_variable)  # Can access global
    print(local_variable)  # Can access local

my_function()
print(global_variable)  # Works
print(local_variable)  # ERROR! Doesn't exist outside function
```

### **Comprehensive Example: Particle in a Box**

**Theory Background:**
A particle in a 1D box (infinite potential walls) has quantized energy levels:

E_n = (n² × h²) / (8 × m × L²)

Where:
- n = quantum number (1, 2, 3, ...)
- h = Planck's constant
- m = particle mass
- L = box length

```python
def particle_in_box_energy(n, L, mass):
    """
    Calculate energy levels for particle in 1D box
    
    Parameters:
    n (int): Quantum number (must be positive integer)
    L (float): Box length in meters
    mass (float): Particle mass in kilograms
    
    Returns:
    float: Energy in Joules
    """
    h = 6.626e-34  # Planck constant
    
    # Check if n is valid
    if n < 1:
        print("Error: n must be positive!")
        return None
    
    # Calculate energy
    energy = (n ** 2) * (h ** 2) / (8 * mass * (L ** 2))
    return energy

def print_energy_levels(max_n, L, mass):
    """
    Display multiple energy levels
    """
    print(f"Energy levels for particle in box (L = {L*1e9:.1f} nm):")
    print("-" * 50)
    
    for n in range(1, max_n + 1):
        E = particle_in_box_energy(n, L, mass)
        E_eV = E / 1.602e-19  # Convert to eV
        print(f"n = {n}: E = {E:.3e} J = {E_eV:.3f} eV")

# Use the functions
electron_mass = 9.109e-31  # kg
box_length = 1e-9  # 1 nanometer

print_energy_levels(5, box_length, electron_mass)
```

**Output Explanation:**
```
Energy levels for particle in box (L = 1.0 nm):
--------------------------------------------------
n = 1: E = 6.024e-20 J = 0.376 eV  ← Ground state
n = 2: E = 2.410e-19 J = 1.504 eV  ← 4× ground state (2²)
n = 3: E = 5.422e-19 J = 3.385 eV  ← 9× ground state (3²)
n = 4: E = 9.639e-19 J = 6.017 eV  ← 16× ground state (4²)
n = 5: E = 1.506e-18 J = 9.402 eV  ← 25× ground state (5²)
```

Notice: Energy increases as n² (quadratic relationship)

### **Practice Problems**

**Problem 1:** Write a function to convert wavelength to frequency

```python
def wavelength_to_frequency(wavelength_nm):
    """
    Convert wavelength to frequency
    
    Parameters:
    wavelength_nm (float): Wavelength in nanometers
    
    Returns:
    float: Frequency in Hz
    """
    c = 3e8  # Speed of light (m/s)
    wavelength_m = wavelength_nm * 1e-9  # Convert to meters
    frequency = c / wavelength_m
    return frequency

# Test
red_light = 650  # nm
freq = wavelength_to_frequency(red_light)
print(f"{red_light} nm light has frequency: {freq:.3e} Hz")
```

---

## **DAY 3: Lists, Tuples & Dictionaries**

### **Theory: Collections of Data**

So far we've stored single values in variables. But what if you need to store many related values? That's where collections come in!

**Analogy:** 
- A variable is like a single box
- A collection is like a shelf with multiple boxes

### **Theory: Lists - Ordered, Changeable Collections**

A list is like a numbered row of boxes. Each box can hold any type of data.

```python
# Creating lists
energy_levels = [-13.6, -3.4, -1.51, -0.85]
particles = ["electron", "proton", "neutron"]
mixed = [1, "hello", 3.14, True]  # Can mix types!
```

**List Indexing (Accessing Elements):**

Python counts starting from 0 (zero-based indexing).

```python
fruits = ["apple", "banana", "cherry", "date"]
#         0        1         2         3      ← indices
#        -4       -3        -2        -1      ← negative indices (from end)

print(fruits[0])   # "apple" (first item)
print(fruits[2])   # "cherry" (third item)
print(fruits[-1])  # "date" (last item)
print(fruits[-2])  # "cherry" (second from end)
```

**Why start at 0?**
Historical computer science reason - it makes math easier internally.

**List Slicing (Getting Multiple Elements):**

```python
numbers = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

print(numbers[2:5])    # [2, 3, 4] - from index 2 up to (not including) 5
print(numbers[:3])     # [0, 1, 2] - from start up to index 3
print(numbers[7:])     # [7, 8, 9] - from index 7 to end
print(numbers[::2])    # [0, 2, 4, 6, 8] - every 2nd element
print(numbers[::-1])   # [9, 8, 7, 6, 5, 4, 3, 2, 1, 0] - reversed!
```

**Syntax: `[start:stop:step]`**
- start: where to begin (inclusive)
- stop: where to end (exclusive)
- step: how many to skip

**Modifying Lists:**

```python
# Create empty list
measurements = []

# Add elements
measurements.append(5.2)  # Add to end
measurements.append(5.5)
measurements.append(5.3)
print(measurements)  # [5.2, 5.5, 5.3]

# Insert at specific position
measurements.insert(1, 5.4)  # Insert at index 1
print(measurements)  # [5.2, 5.4, 5.5, 5.3]

# Remove elements
measurements.remove(5.5)  # Remove specific value
print(measurements)  # [5.2, 5.4, 5.3]

last = measurements.pop()  # Remove and return last element
print(last)  # 5.3
print(measurements)  # [5.2, 5.4]

# Change elements
measurements[0] = 5.1  # Change first element
print(measurements)  # [5.1, 5.4]
```

**Quantum Example: Quantum Numbers**

```python
# Quantum numbers for an electron: [n, l, m, s]
electron_state = [2, 1, 0, 0.5]

# Unpack into variables
n, l, m, s = electron_state

print(f"Principal quantum number: n = {n}")
print(f"Orbital quantum number: l = {l}")
print(f"Magnetic quantum number: m = {m}")
print(f"Spin quantum number: s = {s}")

# Store multiple electron configurations
configurations = [
    [1, 0, 0, 0.5],   # 1s
    [2, 0, 0, -0.5],  # 2s
    [2, 1, -1, 0.5],  # 2p
]

# Access specific configuration
first_config = configurations[0]
print(f"First configuration: {first_config}")
```

### **Theory: Tuples - Ordered, UNCHANGEABLE Collections**

Tuples are like lists but IMMUTABLE (can't be changed after creation).

**When to use tuples:**
- Physical constants (shouldn't change)
- Coordinates that form a unit
- Function return values

```python
# Creating tuples - use parentheses
electron_properties = (9.109e-31, -1.602e-19, 0.5)
#                      mass        charge        spin

# Unpack
mass, charge, spin = electron_properties

# Try to change - ERROR!
# electron_properties[0] = 1.0  # TypeError!

# Why is this useful?
# Tuples are FASTER and use less memory
# They indicate "this shouldn't change"
```

**Tuple vs List:**
```python
my_list = [1, 2, 3]
my_list[0] = 999  # Works! ✓

my_tuple = (1, 2, 3)
# my_tuple[0] = 999  # Error! ✗
```

### **Theory: Dictionaries - Key-Value Pairs**

A dictionary is like a real dictionary: you look up a WORD (key) to find its DEFINITION (value).

**Structure:**
```
{
    key1: value1,
    key2: value2,
    key3: value3
}
```

**Example: Particle Database**

```python
# Create dictionary
electron = {
    'name': 'electron',
    'mass': 9.109e-31,
    'charge': -1.602e-19,
    'spin': 0.5,
    'is_fermion': True
}

# Access values using keys
print(electron['mass'])    # 9.109e-31
print(electron['charge'])  # -1.602e-19

# Add new key-value pair
electron['symbol'] = 'e⁻'
electron['generation'] = 1

# Modify existing value
electron['charge'] = -1  # Store in elementary charge units

# Check if key exists
if 'mass' in electron:
    print(f"Electron mass: {electron['mass']} kg")

# Get all keys
print(electron.keys())

# Get all values
print(electron.values())

# Get all items (key-value pairs)
print(electron.items())
```

**Multiple Particles:**

```python
particles = {
    'electron': {
        'mass': 9.109e-31,
        'charge': -1,
        'spin': 0.5
    },
    'proton': {
        'mass': 1.673e-27,
        'charge': 1,
        'spin': 0.5
    },
    'neutron': {
        'mass': 1.675e-27,
        'charge': 0,
        'spin': 0.5
    }
}

# Access nested dictionary
proton_mass = particles['proton']['mass']
print(f"Proton mass: {proton_mass} kg")

# Iterate through all particles
for particle_name, properties in particles.items():
    print(f"\n{particle_name.upper()}:")
    for property_name, value in properties.items():
        print(f"  {property_name}: {value}")
```

**Output:**
```
ELECTRON:
  mass: 9.109e-31
  charge: -1
  spin: 0.5

PROTON:
  mass: 1.673e-27
  charge: 1
  spin: 0.5

NEUTRON:
  mass: 1.675e-27
  charge: 0
  spin: 0.5
```

### **Theory: List Comprehension - Elegant Way to Create Lists**

Instead of writing loops, you can create lists in one line!

**Traditional way:**
```python
# Calculate first 10 energy levels
energies = []
for n in range(1, 11):
    energy = -13.6 / (n ** 2)
    energies.append(energy)
```

**List comprehension way:**
```python
# Same thing in one line!
energies = [-13.6 / (n ** 2) for n in range(1, 11)]
```

**Syntax:** `[expression for variable in iterable]`

**With conditions:**
```python
# Only bound states (E < 0)
energies = [-13.6 / (n ** 2) for n in range(1, 11)]
bound = [E for E in energies if E < 0]

# Even quantum numbers only
even_levels = [-13.6 / (n ** 2) for n in range(1, 11) if n % 2 == 0]
```

### **Comprehensive Example: Quantum State Generator**

```python
# Generate all valid quantum states for n = 1, 2, 3

"""
Theory: Quantum number rules
- n (principal): 1, 2, 3, ... (any positive integer)
- l (orbital): 0 to n-1
- m (magnetic): -l to +l
- s (spin): +1/2 or -1/2
"""

quantum_states = []

# Generate all valid combinations
for n in range(1, 4):  # n = 1, 2, 3
    for l in range(0, n):  # l = 0 to n-1
        for m in range(-l, l+1):  # m = -l to +l
            for s in [-0.5, 0.5]:  # spin up and down
                state = {
                    'n': n,
                    'l': l,
                    'm': m,
                    's': s,
                    'energy': -13.6 / (n ** 2),
                    'notation': f"|n={n}, l={l}, m={m}, s={s}>"
                }
                quantum_states.append(state)

# Display states
print(f"Total number of states: {len(quantum_states)}")
print("\nFirst few states:")
for i, state in enumerate(quantum_states[:6]):
    print(f"{i+1}. {state['notation']}, E = {state['energy']:.2f} eV")

# Filter: only n=2 states
n2_states = [s for s in quantum_states if s['n'] == 2]
print(f"\nNumber of n=2 states: {len(n2_states)}")

# Group by energy
from collections import defaultdict
by_energy = defaultdict(list)
for state in quantum_states:
    by_energy[state['energy']].append(state)

print("\nStates grouped by energy:")
for energy, states in sorted(by_energy.items()):
    print(f"E = {energy:.2f} eV: {len(states)} states (degeneracy = {len(states)})")
```

**Output Explanation:**
```
Total number of states: 32

First few states:
1. |n=1, l=0, m=0, s=-0.5>, E = -13.60 eV
2. |n=1, l=0, m=0, s=0.5>, E = -13.60 eV
3. |n=2, l=0, m=0, s=-0.5>, E = -3.40 eV
4. |n=2, l=0, m=0, s=0.5>, E = -3.40 eV
5. |n=2, l=1, m=-1, s=-0.5>, E = -3.40 eV
6. |n=2, l=1, m=-1, s=0.5>, E = -3.40 eV

Number of n=2 states: 8

States grouped by energy:
E = -13.60 eV: 2 states (degeneracy = 2)   ← Ground state
E = -3.40 eV: 8 states (degeneracy = 8)    ← First excited (2s + 2p)
E = -1.51 eV: 18 states (degeneracy = 18)  ← Second excited (3s + 3p + 3d)
```

**Key Learning:** Same energy can have multiple states (degeneracy) - important quantum concept!

---

## **DAY 4: NumPy Fundamentals**

### **Theory: Why NumPy?**

**Problem with Python lists for math:**
```python
# Multiplying list by 2 doesn't do math!
my_list = [1, 2, 3]
result = my_list * 2
print(result)  # [1, 2, 3, 1, 2, 3] - just repeats the list!

# To do actual math:
result = [x * 2 for x in my_list]  # [2, 4, 6] - works but slow
```

**NumPy solution:**
```python
import numpy as np

my_array = np.array([1, 2, 3])
result = my_array * 2
print(result)  # [2 4 6] - actual multiplication!
```

**Why NumPy is essential:**
1. **Speed:** 10-100x faster than Python lists
2. **Convenience:** Write math formulas directly
3. **Memory:** Uses less RAM
4. **Functionality:** Built-in math functions
5. **Foundation:** Other libraries (SciPy, Pandas) build on it

### **Installation**

```bash
# If you have Anaconda - already installed! ✓
# If not:
pip install numpy

# Verify
python -c "import numpy; print(numpy.__version__)"
```

