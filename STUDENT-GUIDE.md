# Student Quick Reference Guide
## Master CSMI - C++ & Project Development Course

### 📅 Important Dates

| Milestone | Due Date | Deliverables |
|-----------|----------|--------------|
| **Version 0** | November 24, 2025 | Repository setup, project structure, reformulation |
| **Version 1** | December 11, 2025 | Complete code, CI/CD, Docker, tests |
| **Version 2** | January 13, 2026 | Final report, presentation |

⚠️ **Late submissions:** -5% per day (max 3 days)

### 🎯 Project Goals

**This is an individual assignment.** Build a C++ finite element method (FEM) solver for 2D Poisson equations with:
- Professional C++ code using Eigen and STL
- Modern software engineering practices (Git, CI/CD, Docker)
- Comprehensive documentation and testing
- All work must be your own

### 📦 What You Need to Install

#### Required Software
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install -y cmake g++ libeigen3-dev git docker.io

# macOS (with Homebrew)
brew install cmake eigen git docker

# Testing framework (choose one)
sudo apt-get install -y libgtest-dev  # Google Test
# or download Catch2 header-only
```

#### For Documentation
```bash
# Ubuntu/Debian
sudo apt-get install texlive-full

# macOS
brew install --cask mactex
```

### 🚀 Getting Started

#### 1. Accept GitHub Classroom Assignment
- Click the invitation link provided by instructor
- Your repository will be created automatically
- Clone your repository:
```bash
git clone https://github.com/your-classroom-org/project-yourname.git
cd project-yourname
```

#### 2. Initial Setup (Version 0)
```bash
# Create basic structure
mkdir -p src include tests docs data/meshes results

# Copy templates
cp docs/report-template.tex docs/report.tex
cp docs/presentation-template.tex docs/presentation.tex

# Create initial CMakeLists.txt
touch CMakeLists.txt

# Commit and push
git add .
git commit -m "Initial project structure"
git push origin main
```

#### 3. Start Issue-Driven Development
```bash
# Create issue #1 on GitHub: "Implement mesh reading"

# Create feature branch linked to issue
git checkout -b feature/1-mesh-reading

# Work on your feature
git add src/mesh.cpp include/mesh.hpp
git commit -m "feat: implement mesh reading from .msh files #1"
git push origin feature/1-mesh-reading

# Create pull request on GitHub
# Title: "Feature: Mesh reading (Closes #1)"
# This will automatically close issue #1 when merged
```

### � GitHub Issue Keywords

Use these keywords in commit messages or PR descriptions to automatically close issues:
- `Closes #N` - Closes issue N when merged to main
- `Fixes #N` - Same as Closes
- `Resolves #N` - Same as Closes
- `Refs #N` - References issue N without closing it

**Examples:**
```bash
git commit -m "feat: implement mesh reader. Closes #5"
git commit -m "fix: correct area calculation. Fixes #12"
git commit -m "docs: update README. Refs #8"
```

**In Pull Requests:**
- Title: "Feature: Mesh reader (Closes #5)"
- Description: "This PR implements the mesh reader. Closes #5, Refs #3"

### �📋 Checklist for Each Version

#### Version 0 (Due: Nov 24) ✅
- [ ] Repository accepted and cloned
- [ ] README.md created with project description
- [ ] Project structure created (src/, include/, tests/, docs/)
- [ ] CMakeLists.txt skeleton created
- [ ] .gitignore configured (C++, LaTeX, build artifacts)
- [ ] Problem reformulation written (in report draft)
- [ ] First commit and push completed
- [ ] **Issues created** for Version 1 tasks (planning)
  - [ ] Create milestone "Version 1"
  - [ ] Create issues for main features (mesh reading, assembly, solver, etc.)
  - [ ] Assign issues to milestone
  - [ ] Add appropriate labels
- [ ] GitHub release v0.1.0 created

#### Version 1 (Due: Dec 11) ✅
- [ ] **C++ Implementation**
  - [ ] Mesh reading working
  - [ ] Area and perimeter calculation correct
  - [ ] Assembly algorithm implemented
  - [ ] Linear system solver working
  - [ ] VTK export functional
  - [ ] Quadrature formulas implemented
- [ ] **CMake Build System**
  - [ ] Project compiles successfully
  - [ ] Dependencies handled correctly
  - [ ] Tests integrated
- [ ] **Testing**
  - [ ] Unit tests written and passing
  - [ ] Validation tests included
  - [ ] Coverage > 70% for core components
- [ ] **CI/CD**
  - [ ] .github/workflows/ci.yml created
  - [ ] Build succeeds on push
  - [ ] Tests run automatically
  - [ ] CI badge in README
- [ ] **Docker**
  - [ ] Dockerfile created and working
  - [ ] Image builds successfully
  - [ ] Image published to GitHub Packages
  - [ ] Usage instructions in README
- [ ] **Documentation**
  - [ ] README complete with usage instructions
  - [ ] Code comments added
  - [ ] Report draft updated
- [ ] GitHub release v1.0.0 created

#### Version 2 (Due: Jan 13) ✅
- [ ] **Report**
  - [ ] All sections completed
  - [ ] Figures and tables included
  - [ ] Results analyzed
  - [ ] Bibliography complete
  - [ ] Report compiles to PDF
  - [ ] CI builds report automatically
- [ ] **Presentation**
  - [ ] Slides completed (15-20 minutes)
  - [ ] Presentation compiles to PDF
  - [ ] Rehearsed and timed
- [ ] **Final Polish**
  - [ ] All tests passing
  - [ ] Documentation complete
  - [ ] Docker image up to date
  - [ ] README finalized
- [ ] GitHub release v2.0.0 created
- [ ] Presentation delivered

### 💻 Common Commands

#### Building Your Project
```bash
# Configure
cmake -B build -DCMAKE_BUILD_TYPE=Release

# Build
cmake --build build

# Run
./build/fem_solver --mesh data/meshes/square2d_M0.msh

# Run tests
cd build && ctest --output-on-failure
```

#### Docker Commands
```bash
# Build image
docker build -t fem-solver:latest .

# Run container
docker run -v $(pwd)/data:/app/data \
           -v $(pwd)/results:/app/results \
           fem-solver:latest --config data/config.json

# Push to GitHub Packages
docker tag fem-solver:latest ghcr.io/username/fem-solver:latest
docker push ghcr.io/username/fem-solver:latest
```

#### LaTeX Commands
```bash
# Compile report
cd docs
pdflatex report.tex
pdflatex report.tex  # Run twice for references

# Compile presentation
pdflatex presentation.tex
pdflatex presentation.tex
```

#### Git Workflow (Issue-Driven)

**Standard workflow:**
```bash
# 1. Create issue on GitHub (e.g., issue #5 "Implement mesh reader")

# 2. Create and switch to feature branch
git checkout -b feature/5-mesh-reader

# 3. Make changes and commit (reference the issue)
git add src/mesh.cpp include/mesh.hpp
git commit -m "feat: implement mesh reading from .msh files #5"

# 4. Push to GitHub
git push origin feature/5-mesh-reader

# 5. Create Pull Request on GitHub
#    - Title: "Feature: Mesh reader (Closes #5)"
#    - Description: Explain changes and reference issue
#    - Wait for CI to pass

# 6. Merge PR on GitHub (this closes issue #5)

# 7. Update local main
git checkout main
git pull origin main

# 8. Delete old branch (optional)
git branch -d feature/5-mesh-reader
```

**For sub-issues:**
```bash
# Parent issue #10 "Implement FEM Assembly"
# Sub-issues: #11 "Compute elementary matrices", #12 "Apply boundary conditions"

# Create branch for parent issue
git checkout -b feature/10-fem-assembly

# Work on first sub-issue in the same branch
git add src/elementary_matrix.cpp
git commit -m "feat: compute elementary matrices #11"

# Work on second sub-issue in the same branch
git add src/boundary_conditions.cpp
git commit -m "feat: apply boundary conditions #12"

# Continue until all sub-issues are complete
git add src/assembly.cpp
git commit -m "feat: complete assembly algorithm #10"

# Push to GitHub
git push origin feature/10-fem-assembly

# Create Pull Request that closes all issues
# Title: "Feature: FEM Assembly (Closes #10, #11, #12)"
# Description: Explain implementation of parent and all sub-issues
```

**Release tagging:**
```bash
git checkout main
git pull origin main
git tag -a v1.0.0 -m "Version 1: Complete implementation"
git push origin v1.0.0
```

### 🧪 Testing Your Code

#### Example Test Structure
```cpp
// tests/test_mesh.cpp
#include <gtest/gtest.h>
#include "mesh.hpp"

TEST(MeshTest, LoadSquare4Elements) {
    Mesh mesh("../data/meshes/square2d_4elt.msh");
    EXPECT_EQ(mesh.num_vertices(), 5);
    EXPECT_EQ(mesh.num_elements(), 4);
}

TEST(MeshTest, ComputeArea) {
    Mesh mesh("../data/meshes/square2d_M0.msh");
    double area = mesh.compute_area();
    EXPECT_NEAR(area, 1.0, 1e-10);
}
```

### 📊 Grading Breakdown

| Component | C++ Course | Project Course |
|-----------|------------|----------------|
| C++ Implementation | 30% | - |
| Problem Reformulation | 20% | 5% |
| CMake | 10% | - |
| Version Control | - | 5% |
| CI/CD | - | 10% |
| Testing | 5% | 5% |
| Docker | - | 10% |
| Documentation | 10% | 5% |
| Project Quality | 5% | 10% |
| Report | 20% | 25% |
| Presentation | - | 25% |
| **Total** | **100%** | **100%** |

### 🆘 Getting Help

#### Resources
- **Eigen docs:** https://eigen.tuxfamily.org/
- **CMake tutorial:** https://cmake.org/cmake/help/latest/guide/tutorial/
- **GitHub Actions:** https://docs.github.com/en/actions
- **Docker docs:** https://docs.docker.com/

#### Support
- Office hours: [Schedule TBD]
- Email: [instructor email]
- GitHub Discussions: [classroom discussion board]
- Course forum: [if applicable]

### ⚠️ Common Mistakes to Avoid

1. **Waiting until the last minute** - Start early!
2. **Not testing regularly** - Test as you develop
3. **Committing to main directly** - Use feature branches and PRs
4. **Ignoring CI failures** - Fix them immediately
5. **Not documenting code** - Write comments as you code
6. **Forgetting to create releases** - Tag versions at deadlines
7. **Not backing up work** - Push to GitHub frequently
8. **Copy-pasting code from others or AI without understanding** - You must explain your code
9. **Not following CSMI AI Policy** - See https://csmi.cemosis.fr/fr/csmi/ai-policy.html
10. **Sharing your code with classmates** - This is individual work

### ✅ Success Tips

1. **Start with Version 0 immediately** - Don't procrastinate
2. **Commit often** - Small, frequent commits are better
3. **Test continuously** - Don't wait to write tests
4. **Ask questions early** - Don't struggle alone
5. **Understand every line of code** - Even if AI-assisted, make it yours
6. **Document as you go** - Easier than documenting at the end
7. **Keep CI green** - Fix failures immediately
8. **Practice presentation** - Rehearse multiple times
9. **Follow CSMI AI Policy** - Use AI responsibly as a learning tool

### 📝 Report Writing Tips

- Start writing early, not after code is complete
- Include actual results, not just placeholders
- Explain your design decisions
- Be honest about challenges faced
- Use proper citations
- Check spelling and grammar
- Have someone review before submitting

### 🎤 Presentation Tips

- 15-20 minutes is shorter than you think
- Practice with a timer
- Don't read slides - use bullet points
- Show live demo (in Docker) if possible
- Prepare backup slides for questions
- Test all equipment beforehand
- Know your code thoroughly - you'll be asked questions

### 📞 Contact

For questions about:
- **C++ technical aspects:** [C++ instructor]
- **Project management:** [Project instructor]
- **Mathematical theory:** [Functional analysis colleague]
- **GitHub Classroom:** [Project instructor]

---
