**BACKEND** 

backend/package.json



{

&#x20; "name": "lms-backend",

&#x20; "version": "1.0.0",

&#x20; "description": "Learning Management System Backend",

&#x20; "main": "server.js",

&#x20; "scripts": {

&#x20;   "start": "node server.js",

&#x20;   "dev": "nodemon server.js"

&#x20; },

&#x20; "dependencies": {

&#x20;   "express": "^4.18.2",

&#x20;   "mongoose": "^7.5.0",

&#x20;   "bcryptjs": "^2.4.3",

&#x20;   "jsonwebtoken": "^9.0.2",

&#x20;   "cors": "^2.8.5",

&#x20;   "dotenv": "^16.3.1",

&#x20;   "multer": "^1.4.5-lts.1",

&#x20;   "express-validator": "^7.0.1"

&#x20; },

&#x20; "devDependencies": {

&#x20;   "nodemon": "^3.0.1"

&#x20; }

}



backend/.env



PORT=5000

MONGODB\_URI=mongodb://localhost:27017/lms\_db

JWT\_SECRET=your\_super\_secret\_key\_change\_this

JWT\_EXPIRE=7d



backend/server.js



const express = require('express');

const mongoose = require('mongoose');

const cors = require('cors');

const dotenv = require('dotenv');

const path = require('path');



// Load env vars

dotenv.config();



// Import routes

const authRoutes = require('./routes/auth.routes');

const courseRoutes = require('./routes/course.routes');

const enrollmentRoutes = require('./routes/enrollment.routes');

const assignmentRoutes = require('./routes/assignment.routes');

const discussionRoutes = require('./routes/discussion.routes');



const app = express();



// Middleware

app.use(cors());

app.use(express.json());

app.use(express.urlencoded({ extended: true }));

app.use('/uploads', express.static(path.join(\_\_dirname, 'uploads')));



// Database connection

mongoose.connect(process.env.MONGODB\_URI, {

&#x20; useNewUrlParser: true,

&#x20; useUnifiedTopology: true,

})

.then(() => console.log('MongoDB Connected'))

.catch(err => console.log('MongoDB Error:', err));



// Routes

app.use('/api/auth', authRoutes);

app.use('/api/courses', courseRoutes);

app.use('/api/enrollments', enrollmentRoutes);

app.use('/api/assignments', assignmentRoutes);

app.use('/api/discussions', discussionRoutes);



// Error handling middleware

app.use((err, req, res, next) => {

&#x20; console.error(err.stack);

&#x20; res.status(err.status || 500).json({

&#x20;   success: false,

&#x20;   message: err.message || 'Internal Server Error'

&#x20; });

});



const PORT = process.env.PORT || 5000;

app.listen(PORT, () => {

&#x20; console.log(`Server running on port ${PORT}`);

});



backend/models/User.model.js



const mongoose = require('mongoose');

const bcrypt = require('bcryptjs');



const userSchema = new mongoose.Schema({

&#x20; name: {

&#x20;   type: String,

&#x20;   required: \[true, 'Please add a name'],

&#x20;   trim: true

&#x20; },

&#x20; email: {

&#x20;   type: String,

&#x20;   required: \[true, 'Please add an email'],

&#x20;   unique: true,

&#x20;   lowercase: true,

&#x20;   match: \[/^\\w+(\[\\.-]?\\w+)\*@\\w+(\[\\.-]?\\w+)\*(\\.\\w{2,3})+$/, 'Please add a valid email']

&#x20; },

&#x20; password: {

&#x20;   type: String,

&#x20;   required: \[true, 'Please add a password'],

&#x20;   minlength: 6,

&#x20;   select: false

&#x20; },

&#x20; role: {

&#x20;   type: String,

&#x20;   enum: \['student', 'instructor', 'admin'],

&#x20;   default: 'student'

&#x20; },

&#x20; profilePicture: {

&#x20;   type: String,

&#x20;   default: 'default-avatar.png'

&#x20; },

&#x20; createdAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; }

});



// Encrypt password using bcrypt

userSchema.pre('save', async function(next) {

&#x20; if (!this.isModified('password')) {

&#x20;   next();

&#x20; }

&#x20; const salt = await bcrypt.genSalt(10);

&#x20; this.password = await bcrypt.hash(this.password, salt);

});



// Match user entered password to hashed password in database

userSchema.methods.matchPassword = async function(enteredPassword) {

&#x20; return await bcrypt.compare(enteredPassword, this.password);

};



module.exports = mongoose.model('User', userSchema);



backend/models/Course.model.js



const mongoose = require('mongoose');



const lessonSchema = new mongoose.Schema({

&#x20; title: {

&#x20;   type: String,

&#x20;   required: true

&#x20; },

&#x20; content: {

&#x20;   type: String,

&#x20;   required: true

&#x20; },

&#x20; videoUrl: {

&#x20;   type: String,

&#x20;   default: ''

&#x20; },

&#x20; duration: {

&#x20;   type: Number,

&#x20;   default: 0

&#x20; },

&#x20; order: {

&#x20;   type: Number,

&#x20;   required: true

&#x20; }

});



const courseSchema = new mongoose.Schema({

&#x20; title: {

&#x20;   type: String,

&#x20;   required: \[true, 'Please add a course title'],

&#x20;   trim: true

&#x20; },

&#x20; description: {

&#x20;   type: String,

&#x20;   required: \[true, 'Please add a description']

&#x20; },

&#x20; instructor: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User',

&#x20;   required: true

&#x20; },

&#x20; category: {

&#x20;   type: String,

&#x20;   required: true,

&#x20;   enum: \['Development', 'Business', 'Design', 'Marketing', 'IT \& Software']

&#x20; },

&#x20; thumbnail: {

&#x20;   type: String,

&#x20;   default: 'default-course.jpg'

&#x20; },

&#x20; price: {

&#x20;   type: Number,

&#x20;   default: 0

&#x20; },

&#x20; lessons: \[lessonSchema],

&#x20; enrolledStudents: \[{

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User'

&#x20; }],

&#x20; rating: {

&#x20;   type: Number,

&#x20;   min: 0,

&#x20;   max: 5,

&#x20;   default: 0

&#x20; },

&#x20; createdAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; }

});



module.exports = mongoose.model('Course', courseSchema);



backend/models/Enrollment.model.js



const mongoose = require('mongoose');



const enrollmentSchema = new mongoose.Schema({

&#x20; student: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User',

&#x20;   required: true

&#x20; },

&#x20; course: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Course',

&#x20;   required: true

&#x20; },

&#x20; progress: \[{

&#x20;   lesson: {

&#x20;     type: mongoose.Schema.Types.ObjectId,

&#x20;     ref: 'Course.lessons'

&#x20;   },

&#x20;   completed: {

&#x20;     type: Boolean,

&#x20;     default: false

&#x20;   },

&#x20;   completedAt: Date

&#x20; }],

&#x20; overallProgress: {

&#x20;   type: Number,

&#x20;   default: 0

&#x20; },

&#x20; enrolledAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; },

&#x20; completedAt: Date,

&#x20; certificateIssued: {

&#x20;   type: Boolean,

&#x20;   default: false

&#x20; }

});



module.exports = mongoose.model('Enrollment', enrollmentSchema);



backend/models/Assignment.model.js



const mongoose = require('mongoose');



const assignmentSchema = new mongoose.Schema({

&#x20; course: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Course',

&#x20;   required: true

&#x20; },

&#x20; title: {

&#x20;   type: String,

&#x20;   required: true

&#x20; },

&#x20; description: {

&#x20;   type: String,

&#x20;   required: true

&#x20; },

&#x20; dueDate: {

&#x20;   type: Date,

&#x20;   required: true

&#x20; },

&#x20; totalPoints: {

&#x20;   type: Number,

&#x20;   required: true,

&#x20;   default: 100

&#x20; },

&#x20; attachments: \[String],

&#x20; createdAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; }

});



const submissionSchema = new mongoose.Schema({

&#x20; assignment: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Assignment',

&#x20;   required: true

&#x20; },

&#x20; student: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User',

&#x20;   required: true

&#x20; },

&#x20; content: String,

&#x20; attachments: \[String],

&#x20; submittedAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; },

&#x20; grade: {

&#x20;   type: Number,

&#x20;   min: 0,

&#x20;   max: 100

&#x20; },

&#x20; feedback: String,

&#x20; gradedBy: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User'

&#x20; },

&#x20; gradedAt: Date

});



const Assignment = mongoose.model('Assignment', assignmentSchema);

const Submission = mongoose.model('Submission', submissionSchema);



module.exports = { Assignment, Submission };



backend/middleware/auth.middleware.js



const jwt = require('jsonwebtoken');

const User = require('../models/User.model');



const protect = async (req, res, next) => {

&#x20; let token;



&#x20; if (req.headers.authorization \&\& req.headers.authorization.startsWith('Bearer')) {

&#x20;   try {

&#x20;     // Get token from header

&#x20;     token = req.headers.authorization.split(' ')\[1];



&#x20;     // Verify token

&#x20;     const decoded = jwt.verify(token, process.env.JWT\_SECRET);



&#x20;     // Get user from the token

&#x20;     req.user = await User.findById(decoded.id).select('-password');



&#x20;     if (!req.user) {

&#x20;       return res.status(401).json({ success: false, message: 'User not found' });

&#x20;     }



&#x20;     next();

&#x20;   } catch (error) {

&#x20;     console.error(error);

&#x20;     return res.status(401).json({ success: false, message: 'Not authorized' });

&#x20;   }

&#x20; }



&#x20; if (!token) {

&#x20;   return res.status(401).json({ success: false, message: 'Not authorized, no token' });

&#x20; }

};



const authorize = (...roles) => {

&#x20; return (req, res, next) => {

&#x20;   if (!roles.includes(req.user.role)) {

&#x20;     return res.status(403).json({ 

&#x20;       success: false, 

&#x20;       message: `User role ${req.user.role} is not authorized to access this route` 

&#x20;     });

&#x20;   }

&#x20;   next();

&#x20; };

};



module.exports = { protect, authorize };



backend/controllers/auth.controller.js



const User = require('../models/User.model');

const jwt = require('jsonwebtoken');



// Generate JWT Token

const generateToken = (id) => {

&#x20; return jwt.sign({ id }, process.env.JWT\_SECRET, {

&#x20;   expiresIn: process.env.JWT\_EXPIRE

&#x20; });

};



// @desc    Register user

// @route   POST /api/auth/register

// @access  Public

const register = async (req, res) => {

&#x20; try {

&#x20;   const { name, email, password, role } = req.body;



&#x20;   // Check if user exists

&#x20;   const userExists = await User.findOne({ email });

&#x20;   if (userExists) {

&#x20;     return res.status(400).json({ success: false, message: 'User already exists' });

&#x20;   }



&#x20;   // Create user

&#x20;   const user = await User.create({

&#x20;     name,

&#x20;     email,

&#x20;     password,

&#x20;     role: role || 'student'

&#x20;   });



&#x20;   // Generate token

&#x20;   const token = generateToken(user.\_id);



&#x20;   res.status(201).json({

&#x20;     success: true,

&#x20;     token,

&#x20;     user: {

&#x20;       id: user.\_id,

&#x20;       name: user.name,

&#x20;       email: user.email,

&#x20;       role: user.role

&#x20;     }

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Login user

// @route   POST /api/auth/login

// @access  Public

const login = async (req, res) => {

&#x20; try {

&#x20;   const { email, password } = req.body;



&#x20;   // Check for user email

&#x20;   const user = await User.findOne({ email }).select('+password');



&#x20;   if (!user) {

&#x20;     return res.status(401).json({ success: false, message: 'Invalid credentials' });

&#x20;   }



&#x20;   // Check password

&#x20;   const isMatch = await user.matchPassword(password);



&#x20;   if (!isMatch) {

&#x20;     return res.status(401).json({ success: false, message: 'Invalid credentials' });

&#x20;   }



&#x20;   // Generate token

&#x20;   const token = generateToken(user.\_id);



&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     token,

&#x20;     user: {

&#x20;       id: user.\_id,

&#x20;       name: user.name,

&#x20;       email: user.email,

&#x20;       role: user.role

&#x20;     }

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Get current user

// @route   GET /api/auth/me

// @access  Private

const getMe = async (req, res) => {

&#x20; try {

&#x20;   const user = await User.findById(req.user.id);

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     user: {

&#x20;       id: user.\_id,

&#x20;       name: user.name,

&#x20;       email: user.email,

&#x20;       role: user.role

&#x20;     }

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



module.exports = { register, login, getMe };



backend/controllers/course.controller.js



const Course = require('../models/Course.model');

const Enrollment = require('../models/Enrollment.model');



// @desc    Get all courses

// @route   GET /api/courses

// @access  Public

const getCourses = async (req, res) => {

&#x20; try {

&#x20;   const { category, search, page = 1, limit = 10 } = req.query;

&#x20;   

&#x20;   let query = {};

&#x20;   

&#x20;   if (category) {

&#x20;     query.category = category;

&#x20;   }

&#x20;   

&#x20;   if (search) {

&#x20;     query.title = { $regex: search, $options: 'i' };

&#x20;   }

&#x20;   

&#x20;   const courses = await Course.find(query)

&#x20;     .populate('instructor', 'name email')

&#x20;     .limit(limit \* 1)

&#x20;     .skip((page - 1) \* limit)

&#x20;     .sort('-createdAt');

&#x20;   

&#x20;   const total = await Course.countDocuments(query);

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     courses,

&#x20;     totalPages: Math.ceil(total / limit),

&#x20;     currentPage: page,

&#x20;     total

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Get single course

// @route   GET /api/courses/:id

// @access  Public

const getCourse = async (req, res) => {

&#x20; try {

&#x20;   const course = await Course.findById(req.params.id)

&#x20;     .populate('instructor', 'name email profilePicture');

&#x20;   

&#x20;   if (!course) {

&#x20;     return res.status(404).json({ success: false, message: 'Course not found' });

&#x20;   }

&#x20;   

&#x20;   // Check if user is enrolled (if authenticated)

&#x20;   let isEnrolled = false;

&#x20;   if (req.user) {

&#x20;     const enrollment = await Enrollment.findOne({

&#x20;       student: req.user.id,

&#x20;       course: course.\_id

&#x20;     });

&#x20;     isEnrolled = !!enrollment;

&#x20;   }

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     course,

&#x20;     isEnrolled

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Create course

// @route   POST /api/courses

// @access  Private (Instructor/Admin)

const createCourse = async (req, res) => {

&#x20; try {

&#x20;   req.body.instructor = req.user.id;

&#x20;   const course = await Course.create(req.body);

&#x20;   

&#x20;   res.status(201).json({

&#x20;     success: true,

&#x20;     course

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Update course

// @route   PUT /api/courses/:id

// @access  Private (Instructor/Admin)

const updateCourse = async (req, res) => {

&#x20; try {

&#x20;   let course = await Course.findById(req.params.id);

&#x20;   

&#x20;   if (!course) {

&#x20;     return res.status(404).json({ success: false, message: 'Course not found' });

&#x20;   }

&#x20;   

&#x20;   // Make sure user is course instructor or admin

&#x20;   if (course.instructor.toString() !== req.user.id \&\& req.user.role !== 'admin') {

&#x20;     return res.status(401).json({ success: false, message: 'Not authorized' });

&#x20;   }

&#x20;   

&#x20;   course = await Course.findByIdAndUpdate(req.params.id, req.body, {

&#x20;     new: true,

&#x20;     runValidators: true

&#x20;   });

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     course

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Delete course

// @route   DELETE /api/courses/:id

// @access  Private (Instructor/Admin)

const deleteCourse = async (req, res) => {

&#x20; try {

&#x20;   const course = await Course.findById(req.params.id);

&#x20;   

&#x20;   if (!course) {

&#x20;     return res.status(404).json({ success: false, message: 'Course not found' });

&#x20;   }

&#x20;   

&#x20;   // Make sure user is course instructor or admin

&#x20;   if (course.instructor.toString() !== req.user.id \&\& req.user.role !== 'admin') {

&#x20;     return res.status(401).json({ success: false, message: 'Not authorized' });

&#x20;   }

&#x20;   

&#x20;   await course.remove();

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     message: 'Course deleted successfully'

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Add lesson to course

// @route   POST /api/courses/:id/lessons

// @access  Private (Instructor)

const addLesson = async (req, res) => {

&#x20; try {

&#x20;   const course = await Course.findById(req.params.id);

&#x20;   

&#x20;   if (!course) {

&#x20;     return res.status(404).json({ success: false, message: 'Course not found' });

&#x20;   }

&#x20;   

&#x20;   // Make sure user is course instructor

&#x20;   if (course.instructor.toString() !== req.user.id \&\& req.user.role !== 'admin') {

&#x20;     return res.status(401).json({ success: false, message: 'Not authorized' });

&#x20;   }

&#x20;   

&#x20;   const lesson = {

&#x20;     ...req.body,

&#x20;     order: course.lessons.length + 1

&#x20;   };

&#x20;   

&#x20;   course.lessons.push(lesson);

&#x20;   await course.save();

&#x20;   

&#x20;   res.status(201).json({

&#x20;     success: true,

&#x20;     lesson: course.lessons\[course.lessons.length - 1]

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



module.exports = {

&#x20; getCourses,

&#x20; getCourse,

&#x20; createCourse,

&#x20; updateCourse,

&#x20; deleteCourse,

&#x20; addLesson

};



backend/controllers/enrollment.controller.js



const Enrollment = require('../models/Enrollment.model');

const Course = require('../models/Course.model');



// @desc    Enroll in course

// @route   POST /api/enrollments/:courseId

// @access  Private

const enrollCourse = async (req, res) => {

&#x20; try {

&#x20;   const course = await Course.findById(req.params.courseId);

&#x20;   

&#x20;   if (!course) {

&#x20;     return res.status(404).json({ success: false, message: 'Course not found' });

&#x20;   }

&#x20;   

&#x20;   // Check if already enrolled

&#x20;   const existingEnrollment = await Enrollment.findOne({

&#x20;     student: req.user.id,

&#x20;     course: course.\_id

&#x20;   });

&#x20;   

&#x20;   if (existingEnrollment) {

&#x20;     return res.status(400).json({ success: false, message: 'Already enrolled in this course' });

&#x20;   }

&#x20;   

&#x20;   // Create enrollment

&#x20;   const enrollment = await Enrollment.create({

&#x20;     student: req.user.id,

&#x20;     course: course.\_id,

&#x20;     progress: course.lessons.map(lesson => ({

&#x20;       lesson: lesson.\_id,

&#x20;       completed: false

&#x20;     }))

&#x20;   });

&#x20;   

&#x20;   // Add student to course enrolledStudents

&#x20;   course.enrolledStudents.push(req.user.id);

&#x20;   await course.save();

&#x20;   

&#x20;   res.status(201).json({

&#x20;     success: true,

&#x20;     enrollment

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Get my courses

// @route   GET /api/enrollments/my-courses

// @access  Private

const getMyCourses = async (req, res) => {

&#x20; try {

&#x20;   const enrollments = await Enrollment.find({ student: req.user.id })

&#x20;     .populate('course')

&#x20;     .sort('-enrolledAt');

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     courses: enrollments.map(e => ({

&#x20;       ...e.course.\_doc,

&#x20;       progress: e.overallProgress,

&#x20;       enrolledAt: e.enrolledAt

&#x20;     }))

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



// @desc    Update lesson progress

// @route   PUT /api/enrollments/:courseId/progress

// @access  Private

const updateProgress = async (req, res) => {

&#x20; try {

&#x20;   const { lessonId, completed } = req.body;

&#x20;   

&#x20;   const enrollment = await Enrollment.findOne({

&#x20;     student: req.user.id,

&#x20;     course: req.params.courseId

&#x20;   });

&#x20;   

&#x20;   if (!enrollment) {

&#x20;     return res.status(404).json({ success: false, message: 'Enrollment not found' });

&#x20;   }

&#x20;   

&#x20;   // Update lesson progress

&#x20;   const lessonProgress = enrollment.progress.find(

&#x20;     p => p.lesson.toString() === lessonId

&#x20;   );

&#x20;   

&#x20;   if (lessonProgress) {

&#x20;     lessonProgress.completed = completed;

&#x20;     if (completed) {

&#x20;       lessonProgress.completedAt = new Date();

&#x20;     }

&#x20;   }

&#x20;   

&#x20;   // Calculate overall progress

&#x20;   const completedLessons = enrollment.progress.filter(p => p.completed).length;

&#x20;   enrollment.overallProgress = (completedLessons / enrollment.progress.length) \* 100;

&#x20;   

&#x20;   // Check if course is completed

&#x20;   if (enrollment.overallProgress === 100 \&\& !enrollment.completedAt) {

&#x20;     enrollment.completedAt = new Date();

&#x20;   }

&#x20;   

&#x20;   await enrollment.save();

&#x20;   

&#x20;   res.status(200).json({

&#x20;     success: true,

&#x20;     progress: enrollment.overallProgress,

&#x20;     completed: enrollment.overallProgress === 100

&#x20;   });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

};



module.exports = {

&#x20; enrollCourse,

&#x20; getMyCourses,

&#x20; updateProgress

};



backend/routes/auth.routes.js



const express = require('express');

const router = express.Router();

const { register, login, getMe } = require('../controllers/auth.controller');

const { protect } = require('../middleware/auth.middleware');



router.post('/register', register);

router.post('/login', login);

router.get('/me', protect, getMe);



module.exports = router;



backend/routes/course.routes.js



const express = require('express');

const router = express.Router();

const {

&#x20; getCourses,

&#x20; getCourse,

&#x20; createCourse,

&#x20; updateCourse,

&#x20; deleteCourse,

&#x20; addLesson

} = require('../controllers/course.controller');

const { protect, authorize } = require('../middleware/auth.middleware');



router.get('/', getCourses);

router.get('/:id', protect, getCourse);

router.post('/', protect, authorize('instructor', 'admin'), createCourse);

router.put('/:id', protect, authorize('instructor', 'admin'), updateCourse);

router.delete('/:id', protect, authorize('instructor', 'admin'), deleteCourse);

router.post('/:id/lessons', protect, authorize('instructor', 'admin'), addLesson);



module.exports = router;



backend/routes/enrollment.routes.js



const express = require('express');

const router = express.Router();

const {

&#x20; enrollCourse,

&#x20; getMyCourses,

&#x20; updateProgress

} = require('../controllers/enrollment.controller');

const { protect } = require('../middleware/auth.middleware');



router.get('/my-courses', protect, getMyCourses);

router.post('/:courseId', protect, enrollCourse);

router.put('/:courseId/progress', protect, updateProgress);



module.exports = router;



backend/routes/assignment.routes.js



const express = require('express');

const router = express.Router();

const { protect, authorize } = require('../middleware/auth.middleware');

const { Assignment, Submission } = require('../models/Assignment.model');



// Create assignment

router.post('/', protect, authorize('instructor', 'admin'), async (req, res) => {

&#x20; try {

&#x20;   const assignment = await Assignment.create(req.body);

&#x20;   res.status(201).json({ success: true, assignment });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

});



// Submit assignment

router.post('/:assignmentId/submit', protect, async (req, res) => {

&#x20; try {

&#x20;   const submission = await Submission.create({

&#x20;     assignment: req.params.assignmentId,

&#x20;     student: req.user.id,

&#x20;     ...req.body

&#x20;   });

&#x20;   res.status(201).json({ success: true, submission });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

});



// Grade submission

router.put('/submissions/:submissionId/grade', protect, authorize('instructor', 'admin'), async (req, res) => {

&#x20; try {

&#x20;   const submission = await Submission.findByIdAndUpdate(

&#x20;     req.params.submissionId,

&#x20;     {

&#x20;       grade: req.body.grade,

&#x20;       feedback: req.body.feedback,

&#x20;       gradedBy: req.user.id,

&#x20;       gradedAt: new Date()

&#x20;     },

&#x20;     { new: true }

&#x20;   );

&#x20;   res.status(200).json({ success: true, submission });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

});



module.exports = router;



backend/routes/discussion.routes.js



const express = require('express');

const router = express.Router();

const { protect } = require('../middleware/auth.middleware');

const Discussion = require('../models/Discussion.model');



// Get discussions for a course

router.get('/course/:courseId', protect, async (req, res) => {

&#x20; try {

&#x20;   const discussions = await Discussion.find({ 

&#x20;     course: req.params.courseId,

&#x20;     parent: null 

&#x20;   })

&#x20;   .populate('user', 'name profilePicture')

&#x20;   .populate({

&#x20;     path: 'replies',

&#x20;     populate: { path: 'user', select: 'name profilePicture' }

&#x20;   })

&#x20;   .sort('-createdAt');

&#x20;   

&#x20;   res.status(200).json({ success: true, discussions });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

});



// Create discussion post

router.post('/', protect, async (req, res) => {

&#x20; try {

&#x20;   const discussion = await Discussion.create({

&#x20;     ...req.body,

&#x20;     user: req.user.id

&#x20;   });

&#x20;   

&#x20;   const populatedDiscussion = await discussion.populate('user', 'name profilePicture');

&#x20;   

&#x20;   res.status(201).json({ success: true, discussion: populatedDiscussion });

&#x20; } catch (error) {

&#x20;   res.status(500).json({ success: false, message: error.message });

&#x20; }

});



module.exports = router;



backend/models/Discussion.model.js



const mongoose = require('mongoose');



const discussionSchema = new mongoose.Schema({

&#x20; course: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Course',

&#x20;   required: true

&#x20; },

&#x20; user: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'User',

&#x20;   required: true

&#x20; },

&#x20; title: {

&#x20;   type: String,

&#x20;   required: function() { return !this.parent; }

&#x20; },

&#x20; content: {

&#x20;   type: String,

&#x20;   required: true

&#x20; },

&#x20; parent: {

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Discussion',

&#x20;   default: null

&#x20; },

&#x20; replies: \[{

&#x20;   type: mongoose.Schema.Types.ObjectId,

&#x20;   ref: 'Discussion'

&#x20; }],

&#x20; createdAt: {

&#x20;   type: Date,

&#x20;   default: Date.now

&#x20; }

});



module.exports = mongoose.model('Discussion', discussionSchema);



&#x20;**FRONTEND (React + Tailwind CSS)**

frontend/package.json



{

&#x20; "name": "lms-frontend",

&#x20; "version": "1.0.0",

&#x20; "private": true,

&#x20; "dependencies": {

&#x20;   "react": "^18.2.0",

&#x20;   "react-dom": "^18.2.0",

&#x20;   "react-router-dom": "^6.15.0",

&#x20;   "axios": "^1.5.0",

&#x20;   "react-hot-toast": "^2.4.1",

&#x20;   "react-icons": "^4.11.0",

&#x20;   "react-player": "^2.12.0",

&#x20;   "react-quill": "^2.0.0",

&#x20;   "recharts": "^2.8.0"

&#x20; },

&#x20; "scripts": {

&#x20;   "start": "react-scripts start",

&#x20;   "build": "react-scripts build",

&#x20;   "test": "react-scripts test",

&#x20;   "eject": "react-scripts eject"

&#x20; },

&#x20; "devDependencies": {

&#x20;   "react-scripts": "5.0.1",

&#x20;   "tailwindcss": "^3.3.3",

&#x20;   "autoprefixer": "^10.4.15",

&#x20;   "postcss": "^8.4.29"

&#x20; },

&#x20; "browserslist": {

&#x20;   "production": \[

&#x20;     ">0.2%",

&#x20;     "not dead",

&#x20;     "not op\_mini all"

&#x20;   ],

&#x20;   "development": \[

&#x20;     "last 1 chrome version",

&#x20;     "last 1 firefox version",

&#x20;     "last 1 safari version"

&#x20;   ]

&#x20; }

}



frontend/src/index.js



import React from 'react';

import ReactDOM from 'react-dom/client';

import './index.css';

import App from './App';



const root = ReactDOM.createRoot(document.getElementById('root'));

root.render(

&#x20; <React.StrictMode>

&#x20;   <App />

&#x20; </React.StrictMode>

);



frontend/src/index.css



@tailwind base;

@tailwind components;

@tailwind utilities;



@layer base {

&#x20; body {

&#x20;   @apply bg-gray-50;

&#x20; }

}



@layer components {

&#x20; .btn-primary {

&#x20;   @apply bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition duration-200;

&#x20; }

&#x20; 

&#x20; .btn-secondary {

&#x20;   @apply bg-gray-200 text-gray-800 px-4 py-2 rounded-lg hover:bg-gray-300 transition duration-200;

&#x20; }

&#x20; 

&#x20; .input-field {

&#x20;   @apply w-full px-3 py-2 border border-gray-300 rounded-lg focus:outline-none focus:ring-2 focus:ring-blue-500;

&#x20; }

}



frontend/src/context/AuthContext.js



import React, { createContext, useState, useContext, useEffect } from 'react';

import axios from 'axios';

import toast from 'react-hot-toast';



const AuthContext = createContext();



export const useAuth = () => useContext(AuthContext);



export const AuthProvider = ({ children }) => {

&#x20; const \[user, setUser] = useState(null);

&#x20; const \[loading, setLoading] = useState(true);

&#x20; const \[token, setToken] = useState(localStorage.getItem('token'));



&#x20; // Set axios default header

&#x20; if (token) {

&#x20;   axios.defaults.headers.common\['Authorization'] = `Bearer ${token}`;

&#x20; }



&#x20; useEffect(() => {

&#x20;   if (token) {

&#x20;     fetchUser();

&#x20;   } else {

&#x20;     setLoading(false);

&#x20;   }

&#x20; }, \[token]);



&#x20; const fetchUser = async () => {

&#x20;   try {

&#x20;     const response = await axios.get('http://localhost:5000/api/auth/me');

&#x20;     setUser(response.data.user);

&#x20;   } catch (error) {

&#x20;     console.error('Fetch user error:', error);

&#x20;     logout();

&#x20;   } finally {

&#x20;     setLoading(false);

&#x20;   }

&#x20; };



&#x20; const login = async (email, password) => {

&#x20;   try {

&#x20;     const response = await axios.post('http://localhost:5000/api/auth/login', {

&#x20;       email,

&#x20;       password

&#x20;     });

&#x20;     

&#x20;     const { token, user } = response.data;

&#x20;     localStorage.setItem('token', token);

&#x20;     axios.defaults.headers.common\['Authorization'] = `Bearer ${token}`;

&#x20;     setToken(token);

&#x20;     setUser(user);

&#x20;     toast.success('Login successful!');

&#x20;     return true;

&#x20;   } catch (error) {

&#x20;     toast.error(error.response?.data?.message || 'Login failed');

&#x20;     return false;

&#x20;   }

&#x20; };



&#x20; const register = async (name, email, password, role = 'student') => {

&#x20;   try {

&#x20;     const response = await axios.post('http://localhost:5000/api/auth/register', {

&#x20;       name,

&#x20;       email,

&#x20;       password,

&#x20;       role

&#x20;     });

&#x20;     

&#x20;     const { token, user } = response.data;

&#x20;     localStorage.setItem('token', token);

&#x20;     axios.defaults.headers.common\['Authorization'] = `Bearer ${token}`;

&#x20;     setToken(token);

&#x20;     setUser(user);

&#x20;     toast.success('Registration successful!');

&#x20;     return true;

&#x20;   } catch (error) {

&#x20;     toast.error(error.response?.data?.message || 'Registration failed');

&#x20;     return false;

&#x20;   }

&#x20; };



&#x20; const logout = () => {

&#x20;   localStorage.removeItem('token');

&#x20;   delete axios.defaults.headers.common\['Authorization'];

&#x20;   setToken(null);

&#x20;   setUser(null);

&#x20;   toast.success('Logged out successfully');

&#x20; };



&#x20; const value = {

&#x20;   user,

&#x20;   login,

&#x20;   register,

&#x20;   logout,

&#x20;   loading,

&#x20;   isAuthenticated: !!user

&#x20; };



&#x20; return (

&#x20;   <AuthContext.Provider value={value}>

&#x20;     {children}

&#x20;   </AuthContext.Provider>

&#x20; );

};



frontend/src/components/PrivateRoute.js



import React from 'react';

import { Navigate } from 'react-router-dom';

import { useAuth } from '../context/AuthContext';



const PrivateRoute = ({ children, allowedRoles = \[] }) => {

&#x20; const { isAuthenticated, loading, user } = useAuth();



&#x20; if (loading) {

&#x20;   return (

&#x20;     <div className="flex justify-center items-center h-screen">

&#x20;       <div className="animate-spin rounded-full h-12 w-12 border-b-2 border-blue-600"></div>

&#x20;     </div>

