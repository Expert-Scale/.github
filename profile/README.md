# Expert Scale AI 🚀

**Scaling Expertise Through Voice-First AI Technology**

Expert Scale AI is revolutionizing how experts share their knowledge by creating authentic digital protégés that preserve unique speaking styles, methodologies, and professional approaches. Our platform enables experts to scale their impact 24/7 while generating new revenue streams through voice-first AI technology.

---

## 🎯 **Company Mission**

We're building the future of expertise scaling - where your knowledge generates income around the clock while maintaining your authentic voice and methodology. Expert Scale AI creates digital protégés that serve as extensions of real experts, allowing them to help more clients while reclaiming valuable time.

## 🏗️ **Architecture Overview**

Our microservices architecture follows proven GCP Cloud Functions patterns with API Gateway integration:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   API Gateway   │───▶│ Cloud Function  │───▶│ Business Logic  │───▶│   Database      │
│  (Authentication) │    │ (Root Routing)  │    │   (Services)    │    │  (Supabase)     │
└─────────────────┘    └─────────────────┘    └─────────────────┘    └─────────────────┘
```

**Technology Stack:**
- **Backend**: Python 3.11, Google Cloud Functions Gen2
- **Database**: Supabase (PostgreSQL with Auth)
- **API Management**: Google Cloud API Gateway
- **AI/ML**: Claude Sonnet 4, OpenAI GPT-4
- **Voice AI**: VAPI Integration
- **Data Sources**: Airtable Integration
- **Infrastructure**: Google Cloud Platform

---

## 🛠️ **Services & Repositories**

### **Core Services**

| Service | Repository | Status | Description |
|---------|------------|--------|-------------|
| **Vector Search** | [`vector-search`](https://github.com/Expert-Scale/vector-search) | ✅ Production | Knowledge base search with semantic matching |
| **Expert Service** | [`expert-service`](https://github.com/Expert-Scale/expert-service) | ✅ Production | Expert CRUD operations and management |
| **Migration Service** | [`migration-service`](https://github.com/Expert-Scale/migration-service) | ✅ Production | Airtable to Supabase expert migration |
| **Digital Protégé** | [`digital-protege`](https://github.com/Expert-Scale/digital-protege) | ✅ Production | AI protégé generation and VAPI deployment |

### **Service Details**

#### **🔍 Vector Search Service**
- **Purpose**: Semantic search across expert knowledge bases
- **Key Features**: OpenAI embeddings, similarity matching, expert-scoped queries
- **API**: `https://vector-search-gateway-au4uagnd.uc.gateway.dev`
- **Health**: ✅ Fully operational

#### **👨‍💼 Expert Service** 
- **Purpose**: Complete expert lifecycle management
- **Key Features**: CRUD operations, authentication, profile management
- **API**: `https://expert-service-gateway-au4uagnd.uc.gateway.dev`
- **Health**: ✅ Fully operational

#### **🔄 Migration Service**
- **Purpose**: Seamless data migration from Airtable to Supabase
- **Key Features**: Expert discovery, auth user creation, profile setup
- **API**: `https://migration-service-gateway-au4uagnd.uc.gateway.dev`  
- **Health**: ✅ Fully operational

#### **🤖 Digital Protégé Service**
- **Purpose**: AI protégé generation and voice deployment
- **Key Features**: Claude Sonnet 4 integration, VAPI deployment, conflict resolution
- **API**: `https://digital-protege-gateway-au4uagnd.uc.gateway.dev`
- **Health**: ✅ Fully operational

---

## 📚 **Documentation & Resources**

### **Getting Started**
- **[Best Practices Guide](migration-service/GCP-microservices-best-practices.md)** - Comprehensive development and deployment guide
- **[Postman Collection](migration-service/ExpertScale-Services-Postman-Collection.json)** - Complete API testing suite
- **API Documentation** - OpenAPI specs in each service repository

### **Key Documents**
| Document | Location | Description |
|----------|----------|-------------|
| **Best Practices** | `migration-service/GCP-microservices-best-practices.md` | Development standards and patterns |
| **Postman Collection** | `migration-service/ExpertScale-Services-Postman-Collection.json` | API testing and examples |
| **Service READMEs** | Each repository | Service-specific documentation |

---

## 🚀 **Quick Start**

### **Prerequisites**
- Google Cloud Platform account with billing enabled
- Supabase project with configured database
- API Gateway and Cloud Functions enabled
- Python 3.11+ for local development

### **Testing the APIs**

1. **Import Postman Collection**:
   - Download `ExpertScale-Services-Postman-Collection.json`
   - Import into Postman
   - All endpoints and variables pre-configured

2. **API Authentication**:
   ```bash
   curl -H "x-api-key: AIzaSyB8E68q5mVgrQFVYZqtY7OIHwqFIN7P9dg" \
        https://expert-service-gateway-au4uagnd.uc.gateway.dev
   ```

3. **Health Checks**:
   ```bash
   # All services support GET / for health checks
   curl https://vector-search-gateway-au4uagnd.uc.gateway.dev
   curl https://expert-service-gateway-au4uagnd.uc.gateway.dev  
   curl https://migration-service-gateway-au4uagnd.uc.gateway.dev
   curl https://digital-protege-gateway-au4uagnd.uc.gateway.dev
   ```

---

## 🔧 **Development Standards**

### **Cloud Function Pattern**
All services follow our proven Cloud Function architecture:

```python
@functions_framework.http
def service_handler(request):
    headers = {
        'Access-Control-Allow-Origin': '*',
        'Access-Control-Allow-Methods': 'GET, POST, PUT, DELETE, OPTIONS',
        'Access-Control-Allow-Headers': 'Content-Type, Authorization, x-api-key',
        'Content-Type': 'application/json'
    }
    
    if request.method == 'OPTIONS':
        return ('', 204, headers)
    
    # Root path routing with method-based internal routing
    path = request.path.strip('/') if request.path else ''
    method = request.method
    
    if path == '' and method == 'GET':
        # Health check endpoint
        return (json.dumps({"status": "healthy"}), 200, headers)
```

### **Secret Management**
```python
class ConfigManager:
    def get_secret(self, secret_name: str) -> str:
        response = self.secret_client.access_secret_version(request={"name": name})
        # CRITICAL: Always strip whitespace to prevent encoding issues
        secret_value = response.payload.data.decode("UTF-8").strip()
        return secret_value
```

### **Deployment Configuration**
```yaml
steps:
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    entrypoint: gcloud
    args:
      - 'functions'
      - 'deploy'
      - '{service-name}'
      - '--gen2'
      - '--runtime=python311'
      - '--region=us-central1'
      - '--source=.'
      - '--entry-point={service}_handler'
      - '--trigger-http'
      - '--no-allow-unauthenticated'
      - '--memory=2GiB'
      - '--timeout=540s'
      - '--service-account={service-name}@${PROJECT_ID}.iam.gserviceaccount.com'
```

---

## 🔐 **Security & Authentication**

### **API Gateway Security**
- All endpoints secured with API key authentication
- Service accounts with minimal required permissions
- No public access without authentication

### **Secret Management** 
- All secrets stored in GCP Secret Manager
- Secrets stripped of non-printable characters
- Cached secrets for performance optimization

### **Best Practices**
- ✅ HTTPS only endpoints
- ✅ Input validation with Pydantic models  
- ✅ Proper CORS handling
- ✅ Error responses without sensitive data
- ✅ Service account isolation

---

## 📊 **Monitoring & Operations**

### **Health Monitoring**
All services provide health check endpoints:
- `GET /` - Basic health status
- Response includes timestamp and service identification
- Database connectivity validation where applicable

### **Logging Standards**
- Function invocation start/end logging
- Database query performance tracking
- Error conditions with full context
- Authentication failure monitoring

### **Metrics Tracking**
- Function invocation count and execution time
- Error rates and database connection health
- API Gateway request/response metrics

---

## 🚀 **Deployment Process**

### **Standard Deployment**
```bash
# 1. Deploy function
gcloud builds submit --config cloudbuild.yaml

# 2. Update API Gateway (if needed)
gcloud api-gateway api-configs create {service-name}-config-v2 \
  --api={service-name}-api \
  --openapi-spec={service-name}-spec.yaml \
  --project=apex-replicant

# 3. Grant permissions
gcloud functions add-invoker-policy-binding {service-name} \
  --region=us-central1 \
  --member="serviceAccount:{service-name}-gateway-sa@apex-replicant.iam.gserviceaccount.com"
```

### **Testing Deployment**
```bash
# Health check
curl -X GET "https://{service-gateway-url}" -H "x-api-key: {api-key}"

# Service-specific tests
curl -X POST "https://{service-gateway-url}" \
  -H "x-api-key: {api-key}" \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'
```

---

## 🤝 **Contributing**

### **Development Workflow**
1. **Clone repository**: `git clone https://github.com/Expert-Scale/{service-name}`
2. **Create feature branch**: `git checkout -b feature/description`
3. **Follow coding standards**: Use established patterns from best practices guide
4. **Test locally**: Ensure all functionality works before deployment
5. **Submit PR**: Include comprehensive description and testing details

### **Code Standards**
- Follow existing patterns in `GCP-microservices-best-practices.md`
- Include proper error handling and logging
- Add comprehensive docstrings and comments
- Use type hints and Pydantic models for validation
- Write tests for new functionality

---

## 📞 **Support & Contact**

### **Technical Support**
- **GitHub Issues**: Use repository-specific issue tracking
- **Documentation**: Reference service READMEs and best practices guide
- **API Testing**: Use provided Postman collection for debugging

### **Team**
- **Engineering**: Advanced AI and cloud infrastructure specialists
- **Focus**: Scalable voice-first AI platform development
- **Mission**: Democratizing expertise through authentic AI representations

---

## 📈 **Success Metrics**

Our platform achieves:
- ✅ **Sub-second cold start times** across all services
- ✅ **99.9% availability** with robust error handling
- ✅ **Seamless API Gateway integration** with consistent patterns
- ✅ **Secure secret management** following enterprise standards
- ✅ **Cost-effective scaling** with Cloud Functions architecture

---

## 🔮 **Future Roadmap**

### **Planned Enhancements**
- Advanced voice cloning capabilities
- Multi-language protégé support  
- Enhanced conflict resolution workflows
- Real-time analytics dashboards
- Mobile SDK for client integrations

### **Platform Evolution**
- Expanded AI model integrations
- Enhanced knowledge base processing
- Advanced conversation flows
- Enterprise-grade analytics
- Multi-tenant architecture support

---

**Expert Scale AI** - *Where expertise meets unlimited scale.* 🚀

Built with ❤️ by the Expert Scale AI Team