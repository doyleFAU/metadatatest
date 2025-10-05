doyle bradford, Z23673509

# Video/GIf walkthrough

![Simulator Screen Recording - iPhone 16 Pro - 2025-09-28 at 14 29 05](https://github.com/user-attachments/assets/430162aa-0807-4925-bfef-ea84da077289)

# 📸 Lab Insta Parse - Instagram-like iOS App

An iOS social media application built with Swift and Parse that mimics Instagram's core functionality, allowing users to create accounts, post photos, and view a social media feed.

## 📱 Description

**Lab Insta Parse** is a fully-featured Instagram-like social media application that demonstrates modern iOS development practices. Users can create accounts, log in, post photos with captions, and view a chronological feed of posts from all users. The app features a clean, intuitive interface with real-time data synchronization using Parse as the backend. Recently added to this lab from the other one is the ability to take pictures using your device and bluring posts that were made greater than 24 hours ago.

## ✨ Key Features

### 🔐 User Authentication
- User registration with username, email, and password
- Secure login with session management
- Persistent login across app launches

### 📸 Photo Sharing
- Photo selection from device photo library
- Camera integration for taking photos directly
- Image compression for optimized uploads
- Caption support for photos
- Real-time photo sharing to the feed

### 📱 Social Feed
- Chronological timeline of all posts
- User attribution and post details
- Pull-to-refresh functionality
- Smart filtering (only shows posts from last 24 hours)
- Custom post cells with blur effects

### 🎨 User Experience
- Modern, Instagram-inspired UI design
- Custom typography with Filmotype Jade font
- Smooth animations and transitions
- Responsive design for all iOS devices
- Pull-to-refresh and loading states

## 🏗️ Technical Stack

- **Language**: Swift 5.0+
- **UI Framework**: UIKit with Storyboards
- **Backend**: Parse Server (Back4App)
- **Dependencies**: ParseSwift, AlamofireImage
- **iOS Version**: 14.0+

## 🚀 Getting Started

1. **Clone the repository**
   ```bash
   git clone https://github.com/FAU-Fall2025-iOS-Mobile-App/lab-3-doyleFAU.git
   cd lab-3-doyleFAU/lab_6
   ```

2. **Open in Xcode**
   - Double-click `lab-insta-parse.xcodeproj`
   - Build and run on simulator or device

3. **Create an account and start posting!**

## 📱 App Usage

1. **Sign Up/Login**: Create account or login with existing credentials
2. **Post Photos**: Tap "+" to select photos or take new ones
3. **Add Captions**: Write descriptions for your posts
4. **View Feed**: See all posts from users in chronological order
5. **Refresh**: Pull down to refresh with latest posts

## 🔧 Key Implementation Details

- **Parse Integration**: User authentication and data storage
- **Photo Handling**: PHPickerViewController and UIImagePickerController
- **Data Models**: User and Post structs conforming to Parse protocols
- **Query Optimization**: Only fetch recent posts (last 24 hours)
- **Image Caching**: Efficient loading with AlamofireImage
- **Memory Management**: Proper cleanup and error handling

## 📝 Requirements

- iOS 14.0+
- Xcode 14.0+
- Parse Server account (pre-configured)

## 👥 Author

**Doyle Bradford** - FAU iOS Mobile App Development Lab 3

---

*This project demonstrates modern iOS development with Parse backend integration, user authentication, photo sharing, and social media feed functionality.*

