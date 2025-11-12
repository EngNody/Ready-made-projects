import React from "react";
import Typography from "@mui/material/Typography";
import { Box, Button, useTheme } from "@mui/material";
import { motion } from "motion/react"
import { useNavigate } from "react-router-dom";
import SentimentDissatisfiedIcon from "@mui/icons-material/SentimentDissatisfied";
// import { motion } from "framer-motion";
import { forwardRef } from "react";




const MotionButton = motion(
  forwardRef(function MotionButton(props, ref) {
    return <Button ref={ref} {...props} />;
  })
);




const NotFound = () => {
  const theme = useTheme();
  const navigate = useNavigate();
  return (

  <Box
      sx={{
        height: "80vh",
        display: "flex",
        flexDirection: "column",
        justifyContent: "center",
        alignItems: "center",
        textAlign: "center",
        // background: "linear-gradient(135deg, #141e30, #243b55)",
        color: theme.palette.mode,
        overflow: "hidden",
      }}
    >
      {/* ✨ أيقونة متحركة */}
      <motion.div
        animate={{ y: [0, -15, 0] }}
        transition={{ duration: 2, repeat: Infinity }}
      >
        <SentimentDissatisfiedIcon
          sx={{ fontSize: 100, color: "#e94560", mb: 2 }}
        />
      </motion.div>

      {/* ✨ العنوان */}
      <motion.div
        initial={{ opacity: 0, y: 20 }}
        animate={{ opacity: 1, y: 0 }}
        transition={{ duration: 0.8 }}
        style={{userSelect:"none"}}
      >
        <Typography variant="h2" sx={{ fontWeight: "bold", mb: 1,color: theme.palette.mode }}>
          Oops! 404
        </Typography>
        <Typography variant="h6" sx={{ mb: 4, color: theme.palette.mode }}>
          الصفحة غير موجودة 💔
        </Typography>
      </motion.div>

      {/* ✨ الزر */}
      <motion.div
        whileHover={{ scale: 1.1 }}
        whileTap={{ scale: 0.95 }}
        transition={{ type: "spring", stiffness: 300 }}
      >
       
      </motion.div>
  {/* <Button */}          {/* </Button> */}


<MotionButton whileHover={{ scale: 1.05 }}  whileTap={{ scale: 0.95 }}

          // @ts-ignore
          variant="contained"
          sx={{
            textTransform: "capitalize",
            cursor:"pointer",
            color: "#fff",
            padding:"10px 14px",
            borderRadius: "30px",
            backgroundColor: "#e94560",
            fontWeight: "bold",
                position: "relative", // مهم علشان zIndex يشتغل
                zIndex: 10, // ✨ ده يخلي الزرار فوق الفقاعات

            fontSize: "1rem",
            "&:hover": { backgroundColor: "#ff5c75" },
          }}
          onClick={() => navigate("/")}
        >
          العودة إلى الرئيسية
</MotionButton>

{/* <motion.button
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  style={{
    padding: "10px 20px",
    borderRadius: "30px",
    backgroundColor: "#e94560",
    color: "#fff",
    fontWeight: "bold",
    fontSize: "1rem",
    border: "none",
    cursor: "pointer",
    zIndex: 10,
    position: "relative",
  }}
  onClick={() => navigate("/")}
>
  العودة إلى الرئيسية
</motion.button> */}


      {/* ✨ فقاعات متحركة بالخلفية */}
      <Box
        sx={{
          position: "absolute",
          top: 0,
          left: 0,
          width: "100%",
          height: "100%",
          overflow: "hidden",
          zIndex: 0,
        }}
      >


        {/* {[...Array(6)].map((_, i) => (
          <motion.div
            key={i}
            initial={{ y: "100vh", opacity: 0 }}
            animate={{
              y: ["100vh", "-10vh"],
              // opacity: [0.2, 0.8, 0],
              opacity: [1, 0.8, 0],
              x: [0, Math.random() * 100 - 50],
            }}
            transition={{
              duration: 3 + i * 2,
              repeat: Infinity,
              delay: i,
              ease: "easeInOut",
            }}
            style={{
              position: "absolute",
              bottom: 0,
              left: `${10 + i * 15}%`,
              width: "30px",
              height: "30px",
              borderRadius: "50%",
              zIndex:0
              background: "rgba(71, 63, 63, 0.33)",
              // background: theme.palette.text.primary,
            }}
          ></motion.div>
        ))} */}


      </Box>
    </Box>









    // <Box sx={{marginTop:"50px"}}>
    //   <Typography align="center" color={theme.palette.error.main} variant="h5">
    //     Oops! Page not found
    //     <br />
    //     <br />
    //     Please try again later..
    //   </Typography>
    // </Box>
  );
};

export default NotFound;