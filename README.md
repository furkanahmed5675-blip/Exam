# Exam
import React, { useState, useEffect } from "react";

// Simple exam portal wrapper for Testmoz with device restriction // Uses browser fingerprint via localStorage to prevent multiple attempts from different devices

export default function ExamPortal() { const [authorized, setAuthorized] = useState(false); const [code, setCode] = useState(""); const [message, setMessage] = useState("");

const TESTMOZ_URL = "https://testmoz.com/q/15203092"; // <-- replace with your Testmoz exam link const SECRET_CODES = ["SSC2026A", "SSC2026B", "SSC2026C"]; // unique student codes

useEffect(() => { const usedDevice = localStorage.getItem("exam_device_used"); if (usedDevice) { setMessage("This device has already been used for the exam."); } }, []);

const handleAccess = () => { const usedDevice = localStorage.getItem("exam_device_used");

if (usedDevice) {
  setMessage("Exam already given from this device.");
  return;
}

if (!SECRET_CODES.includes(code)) {
  setMessage("Invalid student code.");
  return;
}

localStorage.setItem("exam_device_used", "true");
setAuthorized(true);

};

if (authorized) { return ( <div className="min-h-screen flex flex-col items-center justify-center bg-gray-100 p-6"> <h1 className="text-2xl font-bold mb-4">Exam Started</h1> <iframe
src={TESTMOZ_URL}
title="Testmoz Exam"
className="w-full max-w-4xl h-[600px] border rounded-2xl shadow"
/> </div> ); }

return ( <div className="min-h-screen flex items-center justify-center bg-gray-100 p-6"> <div className="bg-white p-8 rounded-2xl shadow-xl w-full max-w-md"> <h1 className="text-xl font-bold mb-4">Enter Student Code</h1> <input type="text" placeholder="Enter your exam code" value={code} onChange={(e) => setCode(e.target.value)} className="w-full p-3 border rounded-xl mb-4" /> <button
onClick={handleAccess}
className="w-full bg-blue-600 text-white p-3 rounded-xl"
> Start Exam </button> {message && <p className="text-red-500 mt-4">{message}</p>} </div> </div> ); }
