# Workshop Registration & Confirmation App

A comprehensive React application for managing workshop registrations with participant tracking and duplicate prevention.

## Features

✨ **Core Features:**
- **Registration Form** - User-friendly form to register for workshops
- **Participant List** - Real-time display of all registered participants
- **Confirmation Messages** - Instant feedback for successful registrations or errors
- **Duplicate Prevention** - Automatically prevents multiple registrations with the same email
- **Responsive Design** - Works seamlessly on desktop and mobile devices

## Getting Started

### Prerequisites
- Node.js (v14 or higher)
- npm or yarn

### Installation

1. Navigate to the project directory:
```bash
cd workshop_registration_app
```

2. Install dependencies:
```bash
npm install
```

### Running the Application

Start the development server:
```bash
npm start
```

The app will open in your default browser at `http://localhost:3000`

### Building for Production

Create an optimized production build:
```bash
npm run build
```

## Project Structure

```
workshop_registration_app/
├── public/
│   └── index.html
├── src/
│   ├── components/
│   │   ├── RegistrationForm.js      # Registration form component
│   │   ├── RegistrationForm.css     # Form styling
│   │   ├── ParticipantList.js       # Participant list component
│   │   ├── ParticipantList.css      # Participant list styling
│   │   ├── Confirmation.js          # Confirmation message component
│   │   └── Confirmation.css         # Confirmation styling
│   ├── App.js                        # Main app component
│   ├── App.css                       # App styling
│   ├── index.js                      # React entry point
│   └── index.css                     # Global styles
├── package.json                      # Project dependencies
└── README.md                         # This file
```

## How It Works

1. **Registration**: Users fill out the form with their details (name, email, phone, workshop preference)
2. **Validation**: Form validates all inputs and displays error messages if needed
3. **Duplicate Check**: System checks if the email already exists in the participant list
4. **Storage**: New participants are stored in React state (local storage can be added for persistence)
5. **Confirmation**: User receives instant feedback about successful registration or errors
6. **Management**: Registered participants can be viewed and removed from the list

## Validation Rules

- **Name**: Required field
- **Email**: Required and must be a valid email format
- **Phone**: Required and must be 10 digits
- **Workshop**: Required selection from available workshops

## Available Workshops

- React Basics
- Advanced React
- Node.js Fundamentals
- Full Stack Development
- Web Design

## Technologies Used

- **React** - UI library
- **CSS3** - Styling with gradients and animations
- **JavaScript ES6+** - Application logic

## Future Enhancements

- Add local storage or database persistence
- Export participant list to CSV/PDF
- Email confirmation notifications
- Workshop capacity limits
- Participant payment integration
- Admin dashboard

## License

This project is open source and available under the MIT License.

## Support

For issues or questions, please refer to the project documentation or create an issue in the repository.
