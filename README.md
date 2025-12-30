# StockFlow Backend Case Study

> Backend engineering case study submission for StockFlow – a B2B SaaS Inventory Management System

## Overview

This repository contains a comprehensive solution to a three-part backend engineering case study focused on inventory management system design, code quality, and API development.

The assignment addresses:
1. Code review and debugging of a buggy inventory update endpoint
2. Database schema design for a multi-tenant inventory system
3. Implementation of a low-stock alerts API with sales activity analysis

## Assignment Summary

### Part 1: Code Review & Debugging
- **Identified 8+ critical issues** including race conditions, missing transactions, SKU uniqueness violations, and decimal precision errors
- **Impact analysis** covering data integrity, financial accuracy, and multi-warehouse correctness
- **Production-ready fix** with proper transaction handling, validation, and error recovery

### Part 2: Database Design
- **Comprehensive schema** supporting multi-tenancy, warehouses, products, inventory, suppliers, and bundles
- **12 core tables** with proper normalization, foreign keys, and indexing strategy
- **Explicit documentation** of missing requirements and questions for product team
- **Trade-off analysis** on design decisions and scalability considerations

### Part 3: Low-Stock Alerts API
- **RESTful endpoint** for retrieving low-stock alerts with sales velocity analysis
- **Intelligent alerting** based on recent sales activity and days-until-stockout calculation
- **Performance-optimized** query design with proper indexing and pagination
- **Edge case handling** for zero sales, missing suppliers, and multi-warehouse scenarios

## Full Documentation

📄 **[Complete Case Study Document](docs/case-study.md)**

The full solution includes:
- Detailed technical analysis and rationale
- Complete code implementations with inline documentation
- SQL schema definitions
- API specifications and example responses
- Assumptions, trade-offs, and open questions

## Key Assumptions

- Multi-tenant B2B SaaS environment with company-level data isolation
- Postgres-compatible relational database
- RESTful API design patterns
- Sales activity window of 30 days for low-stock analysis
- Soft-delete approach for data retention and audit requirements

## Technology Context

While implementation details are framework-agnostic, examples assume:
- **Backend**: Python/Django or Node.js/Express patterns
- **Database**: PostgreSQL 14+
- **API Style**: REST with JSON responses
- **Authentication**: Company-scoped JWT or session-based auth (not implemented in scope)

## Notes on Scope

This is a case study submission focused on demonstrating:
- Production-grade thinking and architecture
- Data integrity and correctness
- Clear communication of trade-offs
- Ability to identify and document missing requirements

Time constraints meant certain production elements are documented but not fully implemented:
- Authentication/authorization middleware
- Comprehensive test coverage
- Observability instrumentation
- Rate limiting and caching strategies

These topics are prepared for technical discussion in the interview phase.

**Author**: Vansh Vagadia  
**Submission Date**: 30/12/2025  
**Assignment**: StockFlow Backend Case Study
