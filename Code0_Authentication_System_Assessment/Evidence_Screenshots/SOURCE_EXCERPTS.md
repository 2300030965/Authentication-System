# Source Excerpts (verification evidence)

Excerpts copied verbatim from https://github.com/SrjAdhikari/Authentication-System at commit `c4dd29e`. These are **source-code evidence**, not screenshots; they do not replace your own Code0 screenshots/recordings.

README excerpts: README.md:134, frontend/README.md:79 (VITE_API_BASE_URL); backend/README.md:128 (otp), :133 (invalidate token), :152 (Secure, SameSite=Strict); frontend/README.md:88 (interceptors) - see the files in the repository.

## AF-01 - `frontend/src/pages/auth/Register.jsx` lines 41-56
```js
  41  	const handleRegister = async ({ name, email, password }) => {
  42  		try {
  43  			const response = await signup(name, email, password);
  44  			toast.success(response?.data?.message);
  45  			console.log("User:", response?.data?.message);
  46  
  47  			reset();
  48  			navigate(`/otp/verification/${email}`);
  49  		} catch (error) {
  50  			const message =
  51  				err?.response?.data?.message ||
  52  				err?.message ||
  53  				"Registration failed. Please try again.";
  54  			toast.error(message);
  55  		}
  56  	};
```

## AF-02 - `backend/src/services/auth.service.js` lines 153-179
```js
 153  	// 3. If user exists, generate reset password token
 154  	if (user) {
 155  		try {
 156  			const resetPasswordToken = await user.generateResetPasswordToken();
 157  			console.log(`🔑 Reset password token: ${resetPasswordToken}`);
 158  			await user.save({ validateBeforeSave: false });
 159  
 160  			// 4. Create reset password link
 161  			const resetPasswordUrl = `${APP_ORIGIN}/password/reset/${resetPasswordToken}`;
 162  
 163  			// 5. Send reset password link to user
 164  			sendResetLink(resetPasswordUrl, user.name, email);
 165  		} catch (error) {
 166  			// 6. Clean token fields if email fails to send
 167  			user.resetPasswordToken = undefined;
 168  			user.resetPasswordTokenExpiry = undefined;
 169  			await user.save({ validateBeforeSave: false });
 170  
 171  			console.error(
 172  				"Forgot password email failed to send: ",
 173  				error?.message || error
 174  			);
 175  		}
 176  	} else {
 177  		throw new AppError(404, "User not found");
 178  	}
 179  };
```

## AF-03 - `frontend/src/pages/auth/ResetPassword.jsx` lines 34-42
```js
  34  			const response = await resetPassword(token, password, confirmPassword);
  35  			toast.success(response?.data?.message || "Password reset successfully");
  36  
  37  			setUser(response?.data?.user);
  38  			setIsAuthenticated(true);
  39  
  40  			reset();
  41  			navigate("/login", { replace: true });
  42  		} catch (error) {
```

## AF-03 - `frontend/src/routes/AuthRoute.jsx` lines 10-17
```js
  10  const AuthRoute = () => {
  11  	const { isAuthenticated } = useAuth();
  12  	if (isAuthenticated) {
  13  		return <Navigate to="/profile" replace />;
  14  	}
  15  
  16  	return <Outlet />;
  17  };
```

## AF-04 - `frontend/src/pages/user/Profile.jsx` lines 110-114
```js
 110  						{!user?.verified && (
 111  							<button className="btn btn-sm btn-primary text-white">
 112  								Verify now via email OTP
 113  							</button>
 114  						)}
```

## AF-05 - `frontend/src/pages/auth/Register.jsx` lines 71-78
```js
  71  						{...register("name", {
  72  							required: "Name is required",
  73  							pattern: {
  74  								value: /^[A-Za-z0-9 _]{2,}$/,
  75  								message: "containing only letters, numbers and spaces",
  76  							},
  77  						})}
  78  					/>
```

## AF-05 - `backend/src/models/user.model.js` lines 12-29
```js
  12  		name: {
  13  			type: String,
  14  			required: [true, "Name is required"],
  15  			trim: true,
  16  			minlength: [2, "Name must be at least 2 characters"],
  17  			maxlength: [50, "Name must be at most 50 characters"],
  18  		},
  19  
  20  		email: {
  21  			type: String,
  22  			required: [true, "Email is required"],
  23  			trim: true,
  24  			lowercase: true,
  25  			match: [
  26  				/^\w+([\.-]?\w+)*@\w+([\.-]?\w+)*(\.\w{2,3})+$/,
  27  				"Please provide a valid email",
  28  			],
  29  		},
```

## AF-06 - `backend/src/app.js` lines 86-98
```js
  86  app.use((req, res, next) => {
  87  	if (NODE_ENV === "development") {
  88  		console.log(
  89  			`Request Method: ${req.method}`,
  90  			`URL: ${req.url}`,
  91  			`Headers: ${JSON.stringify(req.headers)}`,
  92  			`Body: ${JSON.stringify(req.body)}`
  93  		);
  94  	} else {
  95  		console.log(`Request: ${req.method} ${req.url} - ip: ${req.ip}`);
  96  	}
  97  	next();
  98  });
```

## AF-07/08 - `backend/src/utils/sendToken.js` lines 12-35
```js
  12  const sendToken = (user, statusCode, message, res) => {
  13  	// 1. Generate token
  14  	const token = user.generateToken();
  15  
  16  	// 2. Send token in cookie
  17  	res.cookie("token", token, {
  18  		expires: cookieExpiryDate,
  19  		httpOnly: true,
  20  	});
  21  
  22  	// 3. Send response
  23  	return res.status(statusCode).json({
  24  		success: true,
  25  		message,
  26  		token,
  27  		user: {
  28  			_id: user._id,
  29  			name: user.name,
  30  			email: user.email,
  31  			verified: user.verified,
  32  			createdAt: user.createdAt,
  33  		},
  34  	});
  35  };
```

## AF-09 - `frontend/src/config/axiosClient.js` lines 5-6
```js
   5  // Backend API URL
   6  const BASE_URL = import.meta.env.VITE_BACKEND_API_URL;
```

## AF-10 - `frontend/src/api/authApi.js` lines 20-25
```js
  20  export const verifyOtp = (email, verificationCode) => {
  21  	return axiosClient.post("/auth/verify-otp", {
  22  		email,
  23  		verificationCode,
  24  	});
  25  };
```

## AF-11 - `backend/src/controllers/auth.controller.js` lines 56-72
```js
  56  //* ✅ LOGOUT CONTROLLER
  57  //* GET /api/v1/auth/logout
  58  //* ===========================
  59  
  60  export const logout = catchErrors(async (req, res) => {
  61  	// 1. Clear the cookie named "token"
  62  	res.cookie("token", "", {
  63  		expires: new Date(Date.now()),
  64  		httpOnly: true,
  65  	});
  66  
  67  	// 2. Send response to user
  68  	return res.status(200).json({
  69  		success: true,
  70  		message: "Logout successful",
  71  	});
  72  });
```

## AF-13 - `backend/src/utils/emailTemplates.js` lines 67-67
```js
  67        <p><strong>Note:</strong> This link will expire in 10 minutes. If you didn't request this, please ignore this email or contact support.</p>
```

## AF-14 - `backend/src/services/auth.service.js` lines 29-40
```js
  29  	// 3. Limit repeated unverified registration attempts
  30  	const attempts = await User.find({
  31  		email,
  32  		verified: false,
  33  	});
  34  
  35  	if (attempts.length >= 3) {
  36  		throw new AppError(
  37  			400,
  38  			"You have exceeded the maximum number of registration attempts (3). Please try again after an hour."
  39  		);
  40  	}
```

## AF-15 - `backend/src/utils/emailTemplates.js` lines 64-64
```js
  64        <p>Hello ${name},</p>
```

## AF-16 - `frontend/src/pages/user/Profile.jsx` lines 92-94
```js
  92  							<p className="text-sm text-gray-500">Role</p>
  93  							<p className="font-medium capitalize">{user?.role || "user"}</p>
  94  						</div>
```

## AF-17 - `frontend/src/App.jsx` lines 24-40
```js
  24  	// On app mount we restore the session by calling /users/me.
  25  	// This is to prevent the user from being redirected to the login page when they refresh the page
  26  	useEffect(() => {
  27  		const fetchUser = async () => {
  28  			try {
  29  				// 🍪 Sends cookie with axios (withCredentials) and receives user if valid
  30  				const response = await getUser();
  31  				setUser(response?.data?.user);
  32  				setIsAuthenticated(true);
  33  			} catch (error) {
  34  				setIsAuthenticated(false);
  35  				setUser(null);
  36  			}
  37  		};
  38  
  39  		fetchUser();
  40  	}, []);
```

## AF-19 - `backend/src/controllers/user.controller.js` lines 3-15
```js
   3  import catchErrors from "../utils/catchErrors.js";
   4  
   5  //* ===========================
   6  //* ✅ GET USER CONTROLLER
   7  //* GET /api/v1/users/me
   8  //* ===========================
   9  
  10  export const getUser = catchErrors(async (req, res, next) => {
  11  	// 1. Get user from request and check if it exists
  12  	const user = req.user;
  13  	if (!user) {
  14  		return next(new AppError(404, "User not found"));
  15  	}
```
