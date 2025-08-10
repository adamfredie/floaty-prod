# Floaty - Product Requirements Document (PRD)

## Executive Summary

**Product Name:** Floaty - AI-Powered Note-Taking & Task Detection Extension  
**Version:** 2.0.0  
**Target Platform:** Browser Extension (Chrome/Edge/Brave)  
**Target Users:** Knowledge workers, researchers, students, and productivity enthusiasts  

Floaty is a modern browser extension that transforms web browsing into a productive note-taking and task management experience. It combines AI-powered content processing with intuitive user interfaces to help users capture, organize, and act on information from any web page.

---

## 1. Product Vision & Mission

### Vision
To become the most seamless and intelligent note-taking companion for web browsing, enabling users to capture insights and convert them into actionable tasks effortlessly.

### Mission
Empower users to transform their web browsing into productive knowledge management by providing AI-enhanced note-taking, smart task extraction, and persistent organization tools that work across all websites.

---

## 2. Target Audience

### Primary Users
- **Knowledge Workers:** Researchers, analysts, content creators who need to capture and organize web-based information
- **Students:** Academic users who gather research materials and need to extract study tasks
- **Productivity Enthusiasts:** Users who want to optimize their web browsing workflow
- **Professionals:** Business users who need to capture meeting notes, project ideas, and action items

### User Personas

#### Persona 1: Research Analyst Sarah
- **Age:** 28-35
- **Role:** Market Research Analyst
- **Pain Points:** Struggles to organize research findings, loses track of action items from articles
- **Goals:** Efficiently capture insights, extract actionable tasks, maintain organized research notes

#### Persona 2: Student Alex
- **Age:** 18-25
- **Role:** University Student
- **Pain Points:** Difficulty organizing study materials, forgetting important tasks from readings
- **Goals:** Create study notes, extract homework tasks, maintain academic organization

---

## 3. Core Features & Requirements

### 3.1 AI-Powered Note-Taking
**Priority:** High  
**Description:** Intelligent note creation with automatic title generation and content processing

**Requirements:**
- Generate descriptive titles (max 50 characters) for notes using AI
- Support context-aware title generation based on surrounding content
- Provide fallback title generation when AI is unavailable
- Store notes with metadata (URL, page title, timestamp)
- Support rich text formatting and organization

**Technical Specifications:**
- Integration with Google Gemini AI API (optional)
- Fallback keyword-based title generation
- Local storage for note persistence
- Cross-tab URL and title tracking

### 3.2 Smart Task Extraction
**Priority:** High  
**Description:** Automatically identify and extract actionable tasks from notes and web content

**Requirements:**
- Extract action items from note content using AI
- Identify task indicators (action words, bullet points, questions)
- Support manual task creation and editing
- Provide task completion tracking
- Limit extracted tasks to 5 per note for quality control

**Technical Specifications:**
- AI-powered task extraction using Gemini API
- Fallback keyword-based extraction algorithm
- Support for 50+ action keywords
- Task scoring system for relevance
- Automatic task deduplication

### 3.3 Text Highlighting & Selection
**Priority:** High  
**Description:** Interactive text selection and highlighting capabilities on web pages

**Requirements:**
- Highlight selected text in yellow on web pages
- Save highlighted text to notes or saved items
- Provide quick actions for selected text (copy, save, extract tasks)
- Support multiple highlight colors (future enhancement)
- Maintain highlight persistence across page reloads

**Technical Specifications:**
- Content script injection for text selection
- DOM manipulation for highlight styling
- Chrome storage API for highlight persistence
- Cross-frame communication for iframe support

### 3.4 Voice Dictation & Text-to-Speech
**Priority:** Medium  
**Description:** Speech-to-text and text-to-speech capabilities for hands-free operation

**Requirements:**
- Speech-to-text for note creation
- Text-to-speech for reading notes aloud
- Support for multiple languages
- Voice command recognition for basic operations
- Background noise handling

**Technical Specifications:**
- Web Speech API integration
- Chrome extension permissions for microphone access
- Speech synthesis for TTS functionality
- Error handling for unsupported browsers

### 3.5 Global Search & Organization
**Priority:** High  
**Description:** Comprehensive search across all saved content with intelligent organization

**Requirements:**
- Search across notes, highlights, saved items, and tasks
- Real-time search results with highlighting
- Filter by content type and date
- Support for tags and categories (future enhancement)
- Export functionality for backup

**Technical Specifications:**
- Client-side search implementation
- Fuzzy matching for typo tolerance
- Search result ranking and relevance scoring
- JSON export format for data portability

---

## 4. User Interface Requirements

### 4.1 Dual Interface Modes

#### Popup Interface
**Purpose:** Quick actions and brief note-taking sessions
- **Size:** 400x600 pixels
- **Behavior:** Closes when clicking outside (standard browser behavior)
- **Use Cases:** Quick notes, fast task creation, brief searches

#### DevTools Panel Interface
**Purpose:** Extended note-taking and task management sessions
- **Size:** Full DevTools panel width
- **Behavior:** Persistent until manually closed
- **Use Cases:** Long writing sessions, detailed task management, research organization

### 4.2 Tab-Based Navigation
**Requirements:**
- Notes tab for note creation and management
- Saved Items tab for bookmarked content
- Highlights tab for highlighted text management
- Tasks tab for task tracking and completion

### 4.3 Dark Mode Support
**Requirements:**
- Toggle between light and dark themes
- Persistent theme preference across sessions
- Consistent styling across all interface elements
- Accessibility considerations for both themes

---

## 5. Technical Requirements

### 5.1 Browser Compatibility
**Supported Browsers:**
- Google Chrome (v88+)
- Microsoft Edge (v88+)
- Brave Browser (v1.20+)

**Manifest Version:** 3.0
**Permissions Required:**
- `storage` - For data persistence
- `notifications` - For user feedback
- `activeTab` - For current page access
- `scripting` - For content script injection
- `clipboardWrite` - For copy functionality
- `tabs` - For tab information access

### 5.2 Performance Requirements
- **Startup Time:** < 2 seconds for popup interface
- **Search Response:** < 500ms for global search
- **AI Processing:** < 3 seconds for title/task generation
- **Memory Usage:** < 50MB for typical usage
- **Storage:** Efficient local storage with data compression

### 5.3 Security Requirements
- No data transmission to external servers (except optional AI API)
- Local storage encryption for sensitive data
- Secure handling of API keys
- Content Security Policy compliance
- Privacy-first design principles

---

## 6. AI Integration Requirements

### 6.1 Google Gemini AI Integration
**Features:**
- Automatic title generation for notes
- Smart task extraction from content
- Content summarization capabilities
- Context-aware processing

**Fallback Systems:**
- Keyword-based title generation
- Rule-based task extraction
- Graceful degradation when AI unavailable
- User notification of AI service status

### 6.2 AI Service Configuration
**Requirements:**
- Optional API key configuration
- Rate limiting and error handling
- Cost optimization for API usage
- User control over AI features

---

## 7. Keyboard Shortcuts & Accessibility

### 7.1 Global Shortcuts
- `Esc` - Close modals
- `/` - Toggle global search
- `Ctrl+Shift+F` / `Cmd+Shift+F` - Toggle search
- `Ctrl+Shift+D` / `Cmd+Shift+D` - Toggle dictation
- `Ctrl+Shift+N` / `Cmd+Shift+N` - Focus note input
- `Ctrl+Shift+T` / `Cmd+Shift+T` - Focus task input

### 7.2 Single-Key Shortcuts
- `N` - Switch to notes tab
- `T` - Switch to tasks tab
- `S` - Switch to saved items tab

### 7.3 Accessibility Requirements
- Keyboard navigation support
- Screen reader compatibility
- High contrast mode support
- Focus management and indicators
- WCAG 2.1 AA compliance

---

## 8. Data Management & Storage

### 8.1 Data Types
- **Notes:** Text content, titles, metadata, action items
- **Saved Items:** URLs, titles, content snippets, timestamps
- **Highlights:** Text selections, page URLs, positions
- **Tasks:** Text, completion status, creation dates
- **Settings:** User preferences, theme, shortcuts

### 8.2 Storage Strategy
- Chrome Storage API for persistence
- Automatic data backup and recovery
- Export functionality for data portability
- Efficient data compression and cleanup

### 8.3 Data Privacy
- No cloud storage or external data transmission
- Local-only data processing
- User control over data retention
- Clear data deletion options

---

## 9. Error Handling & Reliability

### 9.1 Error Scenarios
- Extension context invalidation
- AI service unavailability
- Storage quota exceeded
- Network connectivity issues
- Browser compatibility problems

### 9.2 Recovery Mechanisms
- Automatic reconnection for extension reloads
- Graceful fallback to non-AI features
- Data recovery from backup storage
- User-friendly error messages and guidance

---

## 10. Success Metrics & KPIs

### 10.1 User Engagement
- Daily active users
- Session duration
- Feature usage frequency
- User retention rate

### 10.2 Performance Metrics
- Extension load time
- Search response time
- AI processing success rate
- Error frequency and resolution

### 10.3 User Satisfaction
- User feedback and ratings
- Feature adoption rate
- Support ticket volume
- User retention and churn

---

## 11. Future Enhancements

### 11.1 Planned Features
- **Cloud Sync:** Optional cloud storage for cross-device access
- **Collaboration:** Shared notes and task lists
- **Advanced AI:** More sophisticated content analysis
- **Mobile App:** Companion mobile application
- **API Integration:** Third-party service connections

### 11.2 Technical Improvements
- **Performance Optimization:** Faster loading and processing
- **Offline Support:** Enhanced offline functionality
- **Advanced Search:** Semantic search capabilities
- **Data Analytics:** Usage insights and recommendations

---

## 12. Implementation Timeline

### Phase 1: Core Features (Completed)
- Basic note-taking functionality
- Task extraction and management
- Text highlighting capabilities
- Popup and DevTools interfaces

### Phase 2: AI Integration (Completed)
- Gemini AI integration
- Smart title generation
- Advanced task extraction
- Fallback systems

### Phase 3: Enhanced UX (Current)
- Improved keyboard shortcuts
- Better error handling
- Performance optimizations
- Accessibility improvements

### Phase 4: Advanced Features (Future)
- Cloud synchronization
- Mobile companion app
- Advanced AI capabilities
- Third-party integrations

---

## 13. Risk Assessment

### 13.1 Technical Risks
- **Browser API Changes:** Manifest v3 deprecation
- **AI Service Dependencies:** API rate limits and costs
- **Performance Issues:** Large data sets and memory usage
- **Compatibility Issues:** Browser version fragmentation

### 13.2 Mitigation Strategies
- Regular browser compatibility testing
- Multiple AI service providers
- Performance monitoring and optimization
- Comprehensive error handling and fallbacks

---

## 14. Conclusion

Floaty represents a comprehensive solution for intelligent web-based note-taking and task management. By combining AI-powered content processing with intuitive user interfaces, it addresses the growing need for efficient knowledge management in the digital age.

The product's focus on local-first architecture, cross-platform compatibility, and graceful degradation ensures reliability and user trust. The modular design allows for future enhancements while maintaining core functionality and performance.

Success will be measured by user adoption, engagement metrics, and the ability to seamlessly integrate into users' daily workflows, ultimately transforming how people interact with web content for productivity and knowledge management. 