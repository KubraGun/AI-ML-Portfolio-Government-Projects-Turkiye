# AI-ML-Portfolio-Government-Projects-Turkiye

A collection of domain-specific ML prototypes and system designs exploring public sector applications in Turkey. Started in early 2024 as hands-on learning exercises to understand government digitalization requirements.

## Context
I'm building these projects to learn ML engineering while preparing for roles in Turkey's public sector. Each project is based on publicly available job descriptions, ministry service catalogs, and official digital transformation reports I've researched.

Approach: Using AI-assisted development to accelerate prototyping and learning. This allows me to explore multiple domains and understand different technical requirements faster than traditional learning methods.

Current focus: Converting theoretical knowledge into practical implementations while studying requirements from real government job postings.


## Project Structure

### Hazine ve Maliye Bakanlığı (Treasury & Finance)
Financial anomaly detection system - My primary focus and master's thesis topic.
Transaction pattern analysis, fraud indicator modeling, batch and real-time processing pipelines.

Why this domain: Direct connection to my academic research. Fraud detection combines statistical methods with modern ML approaches, giving me deeper understanding of both theory and practice.

Tech stack: Python, scikit-learn, Pandas, basic MLflow tracking

Status: Most complete implementation, includes working batch processing pipeline

###Adalet Bakanlığı (Justice Ministry)

Legal document retrieval system - Semantic search over court decisions and legal texts.
RAG implementation for legal citation retrieval, document chunking strategies for long-form content.

Learning goal: Understanding domain-specific language processing and semantic search challenges.

Tech stack: Qdrant (vector DB), sentence transformers, basic RAG pipeline

Status: Working prototype for document search, experimenting with chunking strategies

### Sağlık Bakanlığı (Health Ministry)

Clinical information system concepts - Privacy-focused ML approaches.

Research on federated learning theory, RAG for clinical guidelines, privacy-preserving techniques.

Learning goal: Understanding healthcare data constraints and privacy-first ML architecture.

Tech stack: Design documents, basic RAG for medical query testing

Status: Theoretical architecture with proof-of-concept components

### Millî Eğitim Bakanlığı (Education Ministry)
Adaptive learning system - Personalized content recommendation concepts.
Student progress modeling, content sequencing, basic recommendation engine. → EBA

Learning goal: User modeling and personalization algorithms at scale.

Tech stack: Collaborative filtering basics, content-based recommendation experiments

Status: Proof-of-concept recommendation engine, studying deployment patterns

### İçişleri Bakanlığı (Interior Ministry)
Multilingual citizen services chatbot - Turkish/English/Arabic language handling.
Intent classification, basic NLU pipeline, multilingual embeddings experimentation.

Learning goal: Production chatbot requirements and multilingual NLP challenges.

Tech stack: Transformers, intent classification models, basic dialogue management

Status: Working intent classifier, iterating on multilingual edge cases


### Siber Güvenlik Başkanlığı (Cybersecurity Directorate)
Threat intelligence assistant - Malware report processing and IOC extraction.
Automated report summarization, indicator extraction patterns, threat data structuring.

Learning goal: Information extraction from unstructured security documents.

Tech stack: NER models, regex patterns, report parsing scripts

Status: Research phase with experimental parsing implementations


## Technical Learning Areas
### Core ML Pipeline:

- Data preprocessing and validation workflows
- Vector embeddings and similarity search (Qdrant, Milvus)
- RAG pattern implementations for domain-specific QA
- Fine-tuning experiments with LoRA/QLoRA on consumer hardware

### Deployment & Operations:

- Kubernetes basics (local Minikube testing)
- Ray.io for distributed processing concepts
- MLflow for experiment tracking
- Monitoring patterns with Prometheus/Grafana (tutorial implementations)

### Domain Constraints:

- Privacy requirements in government contexts
- Compliance considerations for sensitive data
- Multilingual support challenges
- High-availability system design patterns

## Development Method
I use AI tools (customized prompts and workflows) to accelerate prototyping and learning. This includes architecture design iteration, code scaffolding for deployment configurations, research assistance on domain-specific requirements, and documentation. This approach lets me explore multiple government sectors simultaneously and understand their unique technical challenges. 

## Repository Contents
### Each ministry folder contains:

- Problem definition - What challenge I'm exploring and why
- Architecture docs - System design with component breakdowns
- Code samples - Working implementations where they exist
- Deployment configs - K8s manifests, container setups (tested locally)
- Learning notes - Technical challenges, iterations, things that didn't work
- Interview prep - Domain-specific questions I've prepared while studying

### What This Portfolio Shows
Strengths:

- Breadth of exploration across diverse government sector needs
- End-to-end thinking from data to deployment considerations
- Understanding of realistic constraints: privacy, compliance, multilingual requirements
- Modern ML engineering stack and practices
- AI-assisted development as an efficient learning method

Limitations:

- These are learning projects, not deployed production services
- Broad coverage means less depth per domain
- Limited by consumer hardware and public datasets only
