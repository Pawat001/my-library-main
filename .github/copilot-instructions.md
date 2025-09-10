# GitHub Copilot Instructions

## Project Overview
This is a web application called "my-story-shelves" built for managing a personal library of books. The project uses React with TypeScript and includes features for viewing, adding, and managing books.

## Code Style Guidelines

### General
- Use TypeScript for type safety
- Follow React best practices and hooks
- Use meaningful variable and function names
- Add comments for complex logic
- Keep components focused and single-responsibility

### Components
- Place reusable UI components in `src/components/ui`
- Place page-specific components in `src/components`
- Use functional components with hooks
- Follow consistent prop naming conventions
- Implement proper error handling
- Add loading states where necessary

### State Management
- Use React hooks for local state
- Keep state as close to where it's used as possible
- Follow immutable state update patterns
- Use custom hooks for shared logic

### Styling
- Use Tailwind CSS for styling
- Follow the existing design system
- Maintain responsive design principles
- Keep styles modular and reusable

### TypeScript
- Define proper interfaces in `src/types`
- Use strict type checking
- Avoid using `any` type
- Document complex types

### File Structure
- Keep related files together
- Use consistent file naming (PascalCase for components)
- Organize imports logically
- Keep index files up to date

### Testing
- Write tests for critical functionality
- Test component rendering
- Test user interactions
- Mock external dependencies

### Performance
- Optimize component re-renders
- Lazy load components when appropriate
- Optimize images and assets
- Monitor bundle size

## Security Guidelines
- Validate all user inputs
- Sanitize data before rendering
- Handle sensitive data appropriately
- Implement proper authentication checks

## Accessibility
- Use semantic HTML elements
- Include proper ARIA labels
- Ensure keyboard navigation
- Maintain sufficient color contrast

These guidelines should be followed when making any changes or additions to the codebase.
