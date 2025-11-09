# FEM Solver for 2D Poisson Equations
## Master CSMI - C++ & Project Development Course

[![CI Status](https://github.com/USERNAME/REPO/workflows/CI/badge.svg)](https://github.com/USERNAME/REPO/actions)
[![Docker Image](https://ghcr-badge.egpl.dev/USERNAME/REPO/latest_tag?trim=major&label=latest)](https://github.com/USERNAME/REPO/pkgs/container/fem-solver)

> **Author:** [Your Name]  
> **Student ID:** [Your ID]  
> **Academic Year:** 2025-2026

## 📝 Project Description

This project implements a finite element method (FEM) solver for 2D Poisson-type partial differential equations. The solver reads triangular meshes, assembles the stiffness matrix and load vector, solves the resulting sparse linear system, and exports results for visualization in ParaView.

**Problem Statement:**
```
-Δu = f    in Ω ⊂ ℝ²
u = g      on Γ = ∂Ω
```

## 🎯 Project Status

### Version 0 ✅ (Due: Nov 13, 2025)
- [x] Repository initialized
- [x] Project structure created
- [x] Problem reformulation written
- [x] Initial planning complete

### Version 1 🚧 (Due: Dec 20, 2025)
- [ ] Mesh reading implemented
- [ ] FEM assembly working
- [ ] Linear solver integrated
- [ ] CI/CD pipeline operational
- [ ] Docker image published
- [ ] Tests passing

### Version 2 ⏳ (Due: Jan 13, 2026)
- [ ] Report completed
- [ ] Presentation prepared
- [ ] All deliverables finalized

## 🏗️ Project Structure

```
.
├── CMakeLists.txt           # Build configuration
├── README.md                # This file
├── Dockerfile               # Container configuration
├── .gitignore              # Git ignore rules
├── .github/
│   └── workflows/
│       └── ci.yml          # GitHub Actions CI/CD
├── include/                # Header files
│   ├── mesh.hpp
│   ├── fem_solver.hpp
│   └── ...
├── src/                    # Source files
│   ├── main.cpp
│   ├── mesh.cpp
│   ├── fem_solver.cpp
│   └── ...
├── tests/                  # Unit tests
│   ├── test_mesh.cpp
│   ├── test_assembly.cpp
│   └── ...
├── data/                   # Input data
│   ├── meshes/            # Mesh files (.msh)
│   └── config/            # Configuration files
├── results/               # Output directory
│   └── .gitkeep
└── docs/                  # Documentation
    ├── report.tex
    ├── presentation.tex
    └── figures/
```

## 🚀 Quick Start

### Prerequisites

- C++ compiler (g++ >= 9.0 or clang++ >= 10.0)
- CMake >= 3.15
- Eigen >= 3.3
- Git
- Docker (optional, for containerized execution)

### Installation

#### On Ubuntu/Debian:
```bash
sudo apt-get update
sudo apt-get install -y cmake g++ libeigen3-dev git
```

#### On macOS:
```bash
brew install cmake eigen git
```

### Building

```bash
# Clone repository (if not already done)
git clone <your-repo-url>
cd <repo-name>

# Configure
cmake -B build -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build

# Run tests
cd build && ctest --output-on-failure
```

### Running

```bash
# Basic usage
./build/fem_solver --mesh data/meshes/square2d_M0.msh

# With configuration file
./build/fem_solver --config data/config/default.json

# With output
./build/fem_solver \
    --mesh data/meshes/square2d_M0.msh \
    --output results/solution.vtk
```

## 🐳 Docker Usage

### Pull and Run

```bash
# Pull latest image
docker pull ghcr.io/USERNAME/fem-solver:latest

# Run with volume mounts
docker run -v $(pwd)/data:/app/data \
           -v $(pwd)/results:/app/results \
           ghcr.io/USERNAME/fem-solver:latest \
           --mesh /app/data/meshes/square2d_M0.msh \
           --output /app/results/solution.vtk
```

### Build Locally

```bash
# Build image
docker build -t fem-solver:latest .

# Run
docker run -v $(pwd)/data:/app/data \
           -v $(pwd)/results:/app/results \
           fem-solver:latest \
           --config /app/data/config/default.json
```

## 🧪 Testing

### Running Tests

```bash
cd build
ctest --output-on-failure

# Or with verbose output
ctest -V

# Run specific test
ctest -R MeshTest
```

### Test Coverage

Current test coverage: **XX%** (target: >70%)

| Component | Tests | Coverage |
|-----------|-------|----------|
| Mesh | X | XX% |
| Assembly | X | XX% |
| Solver | X | XX% |
| Post-processing | X | XX% |

## 📊 Results

### Validation Results

#### Mesh Properties

| Mesh | Area | Perimeter | Elements |
|------|------|-----------|----------|
| square2d_4elt | 1.000000 | 4.000000 | 4 |
| square2d_M0 | 1.000000 | 4.000000 | 1474 |
| square2d_M1 | 1.000000 | 4.000000 | 5824 |
| square2d_M2 | 1.000000 | 4.000000 | 23252 |
| square2d_perforated | 0.837725 | 11.5086 | 42184 |

### Solution Visualization

[Add images or links to ParaView visualizations here]

### Performance

[Add performance metrics here]

## 📚 Documentation

- **Full Report:** [docs/report.pdf](docs/report.pdf)
- **Presentation:** [docs/presentation.pdf](docs/presentation.pdf)
- **API Documentation:** [Link to generated docs if applicable]

## 🛠️ Technologies Used

- **Language:** C++17
- **Linear Algebra:** Eigen 3.x
- **Build System:** CMake
- **Testing:** Google Test / Catch2
- **CI/CD:** GitHub Actions
- **Containerization:** Docker
- **Mesh Generation:** Gmsh
- **Visualization:** ParaView (VTK format)

## 📖 Mathematical Background

This solver implements the P1 Lagrange finite element method for the Poisson equation. The weak formulation is:

Find u ∈ H¹_g(Ω) such that:
```
∫_Ω ∇u·∇v dx = ∫_Ω fv dx, ∀v ∈ H¹_0(Ω)
```

This leads to a sparse linear system: **Au = F**

For more details, see the [full report](docs/report.pdf).

## 🔧 Configuration

### Configuration File Format

```json
{
  "mesh_file": "data/meshes/square2d_M0.msh",
  "source_term": {
    "type": "constant",
    "value": 1.0
  },
  "boundary_conditions": {
    "type": "dirichlet",
    "value": 0.0
  },
  "solver": {
    "type": "SparseLU",
    "tolerance": 1e-10
  },
  "output": {
    "vtk_file": "results/solution.vtk",
    "mesh_info": true
  }
}
```

## ⚠️ Academic Integrity

**This is an individual assignment.** All code and documentation must be your own work.

### AI Tool Usage

This project follows the CSMI AI Policy: https://csmi.cemosis.fr/fr/csmi/ai-policy.html

- AI tools (GitHub Copilot, ChatGPT, etc.) may be used as learning aids
- You must understand and be able to explain all code you submit
- Significant AI usage should be documented in your report
- You are responsible for all submitted code

### Development Workflow

Follow an **issue-driven workflow**:

1. **Create an issue** on GitHub for each feature/bug/task
   ```
   Example: Issue #5 "Implement FEM assembly algorithm"
   ```

2. **Create a branch** linked to the issue
   ```bash
   git checkout -b feature/5-fem-assembly
   ```

3. **Make changes and commit** (reference the issue)
   ```bash
   git add src/fem_solver.cpp
   git commit -m "feat: implement assembly algorithm #5"
   ```

4. **Push and create Pull Request**
   ```bash
   git push origin feature/5-fem-assembly
   ```
   - PR title: "Feature: FEM assembly (Closes #5)"
   - PR description: Explain changes and reference issue

5. **Wait for CI to pass**, then merge to main

6. **Clean up**
   ```bash
   git checkout main
   git pull origin main
   git branch -d feature/5-fem-assembly
   ```

**For complex features with sub-tasks:**
- Create parent issue with sub-issues
- Work on all sub-issues in the same parent branch
- Each commit references its specific sub-issue
- Final PR closes parent and all sub-issues: "Closes #5, #6, #7"
- Example commits in branch `feature/5-fem-assembly`:
  ```bash
  git commit -m "feat: compute elementary matrices #6"
  git commit -m "feat: apply boundary conditions #7"
  git commit -m "feat: complete assembly algorithm #5"
  ```

## 📋 TODO

- [ ] Implement mesh reading for .msh format
- [ ] Implement P1 basis functions
- [ ] Implement assembly algorithm
- [ ] Integrate Eigen sparse solver
- [ ] Add VTK export functionality
- [ ] Write comprehensive tests
- [ ] Set up CI/CD pipeline
- [ ] Create Docker image
- [ ] Complete documentation
- [ ] Perform convergence study
- [ ] Write final report
- [ ] Prepare presentation

## 📝 Notes

### Known Issues

[Document any known bugs or limitations here]

### Future Improvements

- Higher-order elements (P2, P3)
- 3D support
- Adaptive mesh refinement
- Parallel execution
- Other PDE types

## 📧 Contact

- **Email:** [your.email@example.com]
- **GitHub:** [@username](https://github.com/username)

## 📜 License

This project is part of academic coursework for Master CSMI at [University Name].

## 🙏 Acknowledgments

- Course instructors: [Names]
- Teaching assistants: [Names]
- Libraries used: Eigen, Gmsh
- References: [List key references]

## 📅 Project Timeline

| Milestone | Date | Status |
|-----------|------|--------|
| Version 0: Setup & Planning | Nov 24, 2025 | ⏳ |
| Version 1: Implementation | Dec 11, 2025 | ⏳ |
| Version 2: Report & Presentation | Jan 13, 2026 | ⏳ |

---

**Last Updated:** [Date]

**Repository:** https://github.com/USERNAME/REPO

**CI Status:** ![CI](https://github.com/USERNAME/REPO/workflows/CI/badge.svg)
